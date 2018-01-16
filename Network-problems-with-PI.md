Need to figure this out, but the raspberry pi will boot, but internet won't work until **dhclient** is invoked. Still unable to figure out why, but found a smelly work around by creating a service that calls **dhclient** after lightdm.service has started. Here is main config files created:

### Step 1 Create rundhclient.sh script:

Created /root/rundhclient.sh script with following contents:

```Bash
#!/bin/bash

LOG="/root/rundhclient.log"
THEDATE=`date`
echo "$THEDATE -- Running dhclient" >> $LOG 2>&1
/sbin/dhclient >> $LOG 2>&1

ping -c 3 www.yahoo.com >> $LOG 2>&1

echo "Try #2" >> $LOG 2>&1
/sbin/dhclient >> $LOG 2>&1

ping -c 3 www.yahoo.com >> $LOG 2>&1

sleep 60

/sbin/dhclient >> $LOG 2>&1

ping -c 3 www.yahoo.com >> $LOG 2>&1
```

Ran **chmod a+x /root/rundhclient.sh**

### Step 2 Create service file:

Created file /etc/systemd/system/dhclient-call.service with following contents:

```Bash
# /etc/systemd/system/dhclient-call.service

[Unit]
Description=Calls dhclient after network is up once
After=lightdm.service

[Service]
Type=oneshot
WorkingDirectory=/root
ExecStart=/root/rundhclient.sh
User=root
Group=root

[Install]
WantedBy=multi-user.target
```

Also ran **chmod a+x dhclient-call.service** from **/etc/systemd/system** directory

### Step 3 Enabled Service

```Bash
systemctl enable dhclient-call.service
```

### Step 4 Reboot and verify

Ran:

```Bash
/sbin/reboot
```

Verified by examining **/root/rundhclient.log** and by running ping to verify network is up
