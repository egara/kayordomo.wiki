# Start Kayordomo On Booting #
This method is only applicable for Linux systems with **systemd** running.

## Systemd Unit ##
First, create a systemd unit:

    sudo nano /lib/systemd/system/kayordomo.service

This is an example of the content for the unit:

```
[Unit]
Description=Kayordomo Service
After=multi-user.target
Conflicts=getty@tty1.service

[Service]
User=osmc
Type=simple
WorkingDirectory=/home/osmc/git/kayordomo/kayordomo
ExecStart=/usr/bin/python3 /home/osmc/git/kayordomo/kayordomo/kayordomo.py
StandardInput=tty-force

[Install]
WantedBy=multi-user.target
```

Please, note the you will have to substitute the path **/home/osmc/git/kayordomo/kayordomo/kayordomo.py** with the location of **kayordomo.py** script on your local filesystem.

Also, change the user if you need to. In this case, kayordomo will run on a **OSMC** system (Raspberry Pi 2) and the installation process has been done using **osmc** user.

## Reload daemons ##
sudo systemctl daemon-reload

## Start kayordomo.service ##
To start the service, just type:

    sudo systemctl start kayordomo.service

In order to let kayordomo.service to boot every time the system restarts, type:

    sudo systemctl enable kayordomo.service

Next time you start the system, kayordomo will run automatically.