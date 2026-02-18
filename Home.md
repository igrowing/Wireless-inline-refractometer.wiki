Welcome to the Wireless-inline-refractometer wiki!

# How to prepare and control the virtual environment
## Configure the Raspberry Pi
Assuming here that you have installed the latest Raspbian, updated and upgrade the software packages.

`sudo nano /boot/firmware/config.txt`

Add this block:
```
# Enable the I2C interface
dtparam=i2c_arm=on

# Mandatory for Pi Zero stability:  Fix the VPU frequency to prevent I2C baudrate drift during CPU spikes
core_freq=250

# Enable 1-wire protocol
dtoverlay=w1-gpio
```

Click `Ctrl-O`, `Enter`, `Ctrl-X`

Enable driver load for i2c and 1-wire:

`sudo nano /etc/modules`

Add this block:
```
i2c-dev
w1-therm
```

Click `Ctrl-O`, `Enter`, `Ctrl-X`

`sudo reboot now`

## Install dependencies
```
sudo apt update
sudo apt install python3-picamera2 python3-opencv python3-flask python3-venv python3-full i2c-tools
```
## Create virtual environment
```
# Adopt packages installed at OS level.
python3 -m venv --system-site-packages ~/vision-env
pip install ipython
```

## Control the environment and the script
```
# Activate venv BEFORE running python scrips
source ~/vision-env/bin/activate

# Run the script
python cserver.py

# Deactivate venv, just in case :)
deactivate
```

# How to run it automatically
## Create the Service File
2. Open a new service file (replace refractometer with your preferred name):
`sudo nano /etc/systemd/system/refractometer.service`

3. Paste the following configuration:
```
[Unit]
Description=Wireless Refractometer Digitizer
After=network.target

[Service]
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

* Check Status: `sudo systemctl status refractometer.service` or `sudo service refractometer status`
* Start service: `sudo systemctl start refractometer.service` or `sudo service refractometer start`
* Stop service: `sudo systemctl stop refractometer.service` or `sudo service refractometer stop`
* Restart service: `sudo systemctl restart refractometer.service` or `sudo service refractometer restart`
* View Live Logs: `journalctl -u refractometer.service -f`

# For developers only - How to develop on Win desktop and run on Raspberry remotely
1. Install WinFsp and SSHFS-Win from https://winfsp.dev/
2. Add network drive as `\\sshfs\pi@192.168.<your.raspi>`
3. Open the connected drive as a project in your editor (PyCharm, MS VS Code, whatever)
4. In PyCharn add `Shell Script` configuration with script text: `ssh pi@192.168.<your.raspi> "source /home/pi/vision-env/bin/activate && python3 /home/pi/your_project/main.py"`

## Making log in easier and faster
### Step 1 — Generate SSH Key (if not already)

In PowerShell:

`ssh-keygen`

Press Enter through defaults.

It will create:

```
C:\Users\<your_user>\.ssh\id_rsa
C:\Users\<your_user>\.ssh\id_rsa.pub
```

### Step 2 — Display Your Public Key

In PowerShell:

`type $env:USERPROFILE\.ssh\id_rsa.pub`


You’ll see a long line starting with:

`ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ...`


Copy that entire line.

### Step 3 — Log Into Raspberry Pi
`ssh pi@192.168.<your.raspi>`

### Step 4 — Prepare .ssh Directory (on Pi)

Inside Pi:

mkdir -p ~/.ssh
chmod 700 ~/.ssh

### Step 5 — Add Public Key

Still on Pi:

`nano ~/.ssh/authorized_keys`


Paste the copied key as a single line.

* Save (Ctrl+O, Enter)
* Exit (Ctrl+X)

Then fix permissions:

`chmod 600 ~/.ssh/authorized_keys`

### Step 6 — Test It

Exit Pi:

`exit`


Now from Windows:

`ssh pi@192.168.<your.raspi>`

If it logs in without password → success.

## How to edit the code on PC and manage the repo on Raspi

