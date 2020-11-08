A systemd service file for running mautrix-facebook from inside the virtualenv. It's useful to isolate the bridge by setting up its own user account, here I have used `/usr/local/src/` as the directory for cloning the repo into.

```
$ sudo adduser --system mautrix-facebook --home /usr/local/src/mautrix-facebook

# /etc/systemd/system/mautrix-facebook.service
[Unit]
Description=Matrix-Facebook bridge

[Service]
WorkingDirectory=~
ExecStart=/usr/local/src/mautrix-facebook/bin/python -m mautrix_facebook
User=mautrix-facebook

[Install]
WantedBy=multi-user.target

$ sudo systemctl daemon-reload
```