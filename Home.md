Welcome to the Wireless-inline-refractometer wiki!

# How to prepare and control the virtual environment
## Install dependencies

## Create virtual environment

## Control the environment and the script


# How to run it automatically
## Create the Service File
2. Open a new service file (replace refractometer with your preferred name):
`sudo nano /etc/systemd/system/refractometer.service`

3. Paste the following configuration:
```
[Unit]
Description=Wireless Refractometer Digitizer
After=network.target

ExecStart=/home/pi/vision-env/bin/python3 /home/pi/cserver.py
WorkingDirectory=/home/pi/
User=pi
Group=pi

# Restart logic: 'always' ensures it restarts after crashes OR intentional kills
Restart=always
# 5-second delay before restarting
RestartSec=5
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```

## Enable and Start the Service
Run these commands to tell the system about the new service and set it to start on every boot:

```
sudo systemctl daemon-reload
sudo systemctl enable refractometer.service
sudo systemctl start refractometer.service
```

## Monitoring and Troubleshooting
To check if it is running correctly or debug crashes using:

* Check Status: `sudo systemctl status refractometer.service`
* View Live Logs: `journalctl -u refractometer.service -f`

