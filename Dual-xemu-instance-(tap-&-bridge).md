Dual xemu instance (tap & bridge)
---------------------------------
To test matchmaking, you can use two xemu instances. I prefer to just use tap devices for this.

You must have both a unique HDD and a unique EEPROM for each instance.

Then create a bridge (if you haven't yet):

```
sudo ip link add br0 type bridge
sudo ip addr add 192.168.5.1/24 dev br0
sudo ip link set br0 up
```

And add tap devices:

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

Disable networking in each xemu config if it is enabled. We will manually create the network via command line.

Now start each instance like:

```
# Instance 0
xemu -config_path xemu_0.toml -net nic,model=nvnet -net tap,ifname=tap0,script=no &

# Instance 1
xemu -config_path xemu_1.toml -net nic,model=nvnet -net tap,ifname=tap1,script=no &
```
