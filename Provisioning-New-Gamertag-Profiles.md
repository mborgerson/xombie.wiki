We will create a new gamertag `dark_master`, with XUID `0xbbbbbbbbbbbbbbbb`.

* Assumption:
  * You are running Linux
  * You are working from this PR https://github.com/XombieOnline/xombie/pull/3
  * You are familiar with using xemu
* Create bridge (see README)
* Uncomment pgadmin service in docker-compose.yml
* Launch the services, eg `docker compose up --build`
* Navigate in your browser to pgAdmin 4 web interface (http://192.168.5.1:9080, admin@xombie.org, xombie)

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

Once tools are built, provision new accounts with:

```
./target/release/mem-card-tool import-account-toml ./dark_master.toml raw ./dark_master.img
```

This will add the new account to the XMU image. Finally, boot xemu and attach `dark_master.img` again. The XBL profile will appear on the memory card and you can use the official dashboard to copy it to your HDD. Don't forget to update your DNS settings before connecting.

Bonus points: Automate all of this



