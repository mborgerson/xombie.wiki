* Assumption:
  * You are running Linux
  * You are working from my dev branch, which just includes a few patches to get things going: https://github.com/mborgerson/xombie/tree/dev
  * You are familiar with using xemu
* Create bridge (see README)
* Launch the services, eg `docker compose up --build`
* Navigate in your browser to pgAdmin 4 web interface (http://192.168.5.1:9080, admin@xombie.org, xombie)

Provisioning Machine Accounts
-----------------------------
Default installation already has a machine account to test with. Here's how you can add another.

Use [XboxEepromEditor](https://github.com/Ernegien/XboxEepromEditor) to create a new (or load your existing) EEPROM for use with xemu.

We will create a new account for machine with serial number `605656256488` and xuid `0xaaaaaaaaaaaaaaaa`. Get your serial number from the EEPROM editor.

Add machine account and xuid to `clients` table. Update number in gamertag accoundingly, with `SN.` prefix:

```
"xuid","gamertag"
"aaaaaaaaaaaaaaaa","SN.605656256488"
```

Add machine serial number and MAC address to `machines` table, get these numbers from your EEPROM:

```
"xuid","serial","macaddress"
"aaaaaaaaaaaaaaaa","605656256488","00:50:f2:c6:f4:8a"
```

Finally add keys for the machine. You'll have 5 keys to add, `online_key` and `hdd_key` must match what's in your EEPROM.

```
"xuid","kvno","key","key_type"
"aaaaaaaaaaaaaaaa",1,"FDAEAD370E861955F733F84315182D75","online_key"
"aaaaaaaaaaaaaaaa",1,"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","sg_service_session_key"
"aaaaaaaaaaaaaaaa",1,"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","tgs_client_session_key"
"aaaaaaaaaaaaaaaa",1,"3E656C8323953E6C2183E5E593A07C3D","hdd_key"
"aaaaaaaaaaaaaaaa",1,"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa","client_master_key"
```

Now booting xemu with NAT enabled, and the EEPROM you created, and a properly configured DNS server should allow passing the connection test, if you have merged my branch at https://github.com/mborgerson/xombie/tree/hacks.

<img src=https://user-images.githubusercontent.com/8210/186838187-6d51e98a-2a30-4e23-bffb-e50ec6681bee.png width=400 />

Provisioning Gamertags
----------------------
We will create a new gamertag `dark_master`, with xuid `0xbbbbbbbbbbbbbbbb`.

Add gamertag and xuid to `clients` table:

```
"xuid","gamertag"
"bbbbbbbbbbbbbbbb","dark_master"
```

Add client keys to the `client_keys` table:

```
"xuid","kvno","key","key_type"
"bbbbbbbbbbbbbbbb",1,"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","online_key"
"bbbbbbbbbbbbbbbb",1,"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","sg_service_session_key"
"bbbbbbbbbbbbbbbb",1,"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","tgs_client_session_key"
"bbbbbbbbbbbbbbbb",1,"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb","client_master_key"
```

Next prepare a file `dark_master.toml` that looks like:

```
xuid = [187, 187, 187, 187, 187, 187, 187, 187]
gamertag = "dark_master"
domain = "xbox.com"
realm = "passport.net"
key = [187, 187, 187, 187, 187, 187, 187, 187, 187, 187, 187, 187, 187, 187, 187, 187]
```

Then prepare a memory card image `dark_master.img` as a formatted XMU image. You can format an XMU image with xemu. Follow [this guide](https://xemu.app/docs/xmus) if you don't know how. Boot with dash and let it initialize the drive, then shut down xemu.

Build the tools for local use if you haven't (this actually builds everything, which you can do for faster development, again see README). You can do this like:

```
docker run -it --rm -v $PWD:/work -w /work -eCARGO_HOME=/work/cargo rust:1.62-slim-buster cargo build --release
```

Once tools are built, create and add the account to the XMU image with:

```
./target/release/mem-card-tool import-account-toml ./dark_master.toml raw ./dark_master.img
```

This will add the new account to the XMU image.

Finally, boot xemu and attach `dark_master.img` again. The XBL profile will appear on the memory card and you can use the official dashboard to copy it to your HDD. Don't forget to update your DNS settings before connecting. With this you should be able to log in to XBL.

<img src=https://user-images.githubusercontent.com/8210/186838108-f8b22cd2-92d5-42be-b111-23f205e22ee9.png width=640 />

MOTD text requires MOTD PR for now.

Bonus points
------------
Automate all of this and make it a service
