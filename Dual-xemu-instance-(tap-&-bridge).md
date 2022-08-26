To test matchmaking, you can use two xemu instances. I prefer to just use tap devices for this.

You must have both a unique HDD and a unique EEPROM for each instance.

Then create a bridge (if you haven't yet):

```
sudo ip link add br0 type bridge
sudo ip addr add 192.168.5.1/24 dev br0
sudo ip link set br0 up
```

and add tap devices:

```
sudo ip tuntap add tap0 mode tap user $(whoami)
sudo ip link set tap0 up
sudo ip link set tap0 master br0

sudo ip tuntap add tap1 mode tap user $(whoami)
sudo ip link set tap1 up
sudo ip link set tap1 master br0
```

You may need to adjust iptables rules to enable proper forwarding:

```
sudo iptables -I FORWARD -i br0 -o br0 -j ACCEPT
```

Run a DHCPD server on the bridge:

<details>
<summary>Open for udhcpd.conf</summary>

```
# Sample udhcpd configuration file (/etc/udhcpd.conf)

# The start and end of the IP lease block

start		192.168.5.20	#default: 192.168.0.20
end		192.168.5.254	#default: 192.168.0.254


# The interface that udhcpd will use

interface	br0		#default: eth0


# The maximim number of leases (includes addressesd reserved
# by OFFER's, DECLINE's, and ARP conficts

#max_leases	254		#default: 254


# If remaining is true (default), udhcpd will store the time
# remaining for each lease in the udhcpd leases file. This is
# for embedded systems that cannot keep time between reboots.
# If you set remaining to no, the absolute time that the lease
# expires at will be stored in the dhcpd.leases file.

#remaining	yes		#default: yes


# The time period at which udhcpd will write out a dhcpd.leases
# file. If this is 0, udhcpd will never automatically write a
# lease file. (specified in seconds)

#auto_time	7200		#default: 7200 (2 hours)


# The amount of time that an IP will be reserved (leased) for if a
# DHCP decline message is received (seconds).

#decline_time	3600		#default: 3600 (1 hour)


# The amount of time that an IP will be reserved (leased) for if an
# ARP conflct occurs. (seconds

#conflict_time	3600		#default: 3600 (1 hour)


# How long an offered address is reserved (leased) in seconds

#offer_time	60		#default: 60 (1 minute)

# If a lease to be given is below this value, the full lease time is
# instead used (seconds).

#min_lease	60		#defult: 60


# The location of the leases file

#lease_file	/var/lib/misc/udhcpd.leases	#defualt: /var/lib/misc/udhcpd.leases
lease_file ./udhcpd.leases

# The location of the pid file
#pidfile	/var/run/udhcpd.pid	#default: /var/run/udhcpd.pid
pidfile ./udhpcd.pid

# Everytime udhcpd writes a leases file, the below script will be called.
# Useful for writing the lease file to flash every few hours.

#notify_file				#default: (no script)

#notify_file	dumpleases	# <--- useful for debugging

# The following are bootp specific options, setable by udhcpd.

#siaddr		192.168.0.22		#default: 0.0.0.0

#sname		zorak			#default: (none)

#boot_file	/var/nfs_root		#default: (none)

# The remainer of options are DHCP options and can be specifed with the
# keyword 'opt' or 'option'. If an option can take multiple items, such
# as the dns option, they can be listed on the same line, or multiple
# lines. The only option with a default is 'lease'.

#Examles
opt	dns	192.168.5.1 192.168.5.1
option	subnet	255.255.255.0
opt	router	192.168.10.2
opt	wins	192.168.10.10
option	dns	129.219.13.81	# appened to above DNS servers for a total of 3
option	domain	local
option	lease	864000		# 10 days of seconds


# Currently supported options, for more info, see options.c
#opt subnet
#opt timezone
#opt router
#opt timesrv
#opt namesrv
#opt dns
#opt logsrv
#opt cookiesrv
#opt lprsrv
#opt bootsize
#opt domain
#opt swapsrv
#opt rootpath
#opt ipttl
#opt mtu
#opt broadcast
#opt wins
#opt lease
#opt ntpsrv
#opt tftp
#opt bootfile
#opt wpad

# Static leases map
#static_lease 00:60:08:11:CE:4E 192.168.0.54
#static_lease 00:60:08:11:CE:3E 192.168.0.44
```

</details>

`sudo udhcpd -f ./udhcpd.conf`

Bring up the services if you have not yet

```
docker compose up --build
```

Disable networking in each xemu config if it is enabled. We will manually create the network via command line.

Now start each instance like:

```
# Instance 0
xemu -config_path xemu_0.toml -net nic,model=nvnet -net tap,ifname=tap0,script=no &

# Instance 1
xemu -config_path xemu_1.toml -net nic,model=nvnet -net tap,ifname=tap1,script=no &
```

You should be able to host a game on one instance and join from the other via quick match. It is a little buggy.

![Screenshot from 2022-08-24 01-01-29](https://user-images.githubusercontent.com/8210/186848012-4752d809-4019-48c2-9bb5-3af929cc6303.png)

