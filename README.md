# OracleXE
This repository contains readme file which contains installation guide of "Oracle XE DBMS 21C" on Debian based systems , tested on Ubuntu 24.*++

# Oracle-XE Installation guide
Step-by-step instructions for installing Oracle Database XE 21c on Debian/Ubuntu systems (tested on Ubuntu 24+).  

This is an installation guide of Oracle-SQL XE Database Management System on Debian-Based Systems. In some steps, there might be an error causing permission 
denied. In that case use "sudo -i" or "sudo su". Then go through cd/home/<place your username>
---
## Pre-requisites:

### Step-01:

```bash
sudo apt-get update
sudo apt-get install -y unixodbc
```

### Step-02:

The "libaio1" package is removed in Ubuntu 24.*++. Download and install manually:

```bash
wget http://archive.ubuntu.com/ubuntu/pool/main/liba/libaio/libaio1_0.3.112-13build1_amd64.deb
sudo apt install ./libaio1_0.3.112-13build1_amd64.deb
```

### Step 03:

**Check:**

```bash
ldconfig -p | grep libaio # Will show libaio

sudo nano /etc/sysctl.d/60-oracle.conf 

# Paste the following contents in the file:

fs.file-max=6815744
net.ipv4.ip_local_port_range=9000 65000
kernel.shmmax=8589934592 # Just change the value here
kernel.sem=250 32000 100 128

# Press CTRL + O, Then ENTER, Then CTRL+X
sudo systemctl start procps
```

### Step 04:

```bash
sudo nano /sbin/chkconfig

# Paste the contents, save and exit;

#!/bin/bash
file=/etc/init.d/oracle-xe-21c
if [[ ! `tail -n1 $file | grep INIT` ]]; then
echo >> $file
echo '### BEGIN INIT INFO' >> $file
echo '# Provides: OracleXE' >> $file
echo '# Required-Start: $remote_fs $syslog' >> $file
echo '# Required-Stop: $remote_fs $syslog' >> $file
echo '# Default-Start: 2 3 4 5' >> $file
echo '# Default-Stop: 0 1 6' >> $file
echo '# Short-Description: Oracle Express Edition' >> $file
echo '### END INIT INFO' >> $file
fi
update-rc.d oracle-xe-21c defaults 80 01

# save and exit

sudo chmod 755 /sbin/chkconfig
```

### Step 05:

```bash
sudo nano /etc/rc2.d/S01shm_load

# Paste the following content in the file (Only if this doesn't exist, if it does, leave it as it is), Save and exit:

#!/bin/sh
case "$1" in
  start)
    mkdir /var/lock/subsys 2>/dev/null
    touch /var/lock/subsys/listener
    rm /dev/shm 2>/dev/null
    mkdir /dev/shm 2>/dev/null
    ;;
  *)
    echo error
    exit 1
    ;;
esac

# Save and exit

sudo chmod 755 /etc/rc2.d/S01shm_load
sudo reboot
```

**Open the terminal and verify this: Expected Output:** fs.file-max = 6815744

```bash
ln -s /usr/bin/awk /bin/awk   # (if not already exists)
mkdir -p /var/lock/subsys
touch /var/lock/subsys/listener
sysctl fs.file-max
```

### Step 06:

- Download the RPM from official Website:

**Convert to debian:**

```bash
sudo apt-get install alien
sudo alien --scripts --to-deb oracle-database-xe-21c-1.0-1.ol8.x86_64.rpm # You can change the version from what you have downloaded

# Install the debian:
sudo apt install ./oracle-database-xe-21c_1.0-2_amd64.deb

# Configure: It will prompt for password which you are going to use:
sudo /etc/init.d/oracle-xe-21c configure
```
----
## Debugging Issues:

**No valid IP Address returned for the host <username>.
Oracle Net Services configuration failed. The exit code is 1**

Check hostname resolution:

- hostname
- hostname -I

hostname would show you your username,  and hostname -I would return IPV4 address like (like 192.168.x.x or 127.0.1.1). Make sure your hostname is mapped to
127.0.0.1:

- sudo nano /etc/hosts:

**Expected output:**

127.0.0.1   localhost
127.0.1.1   <username>

### Retry configuration:

- sudo /etc/init.d/oracle-xe-21c configure
- Set configuration manually:
- sudo -u oracle lsnrctl start

### Warning:

Unable to copy the file "/tmp/oratab" to "/etc/oratab".

This usually means permission issues. If /etc/oratab doesn’t exist, Oracle sometimes fails to create it. You can fix it manually:

- echo "XE:/opt/oracle/product/21c/dbhomeXE:N" | sudo tee /etc/oratab
- sudo chown root:root /etc/oratab
- sudo chmod 644 /etc/oratab

**Verify Contents:**

- cat /etc/oratab

Expected Output: XE:/opt/oracle/product/21c/dbhomeXE:N

### How to check if oracle is running:

```bash
1) sudo /etc/init.d/oracle-xe-21c status

# Enable autostart at boot:
- sudo update-rc.d oracle-xe-21c defaults
```

**Start/Disable Manually:**

```bash
sudo /etc/init.d/oracle-xe-21c start
sudo /etc/init.d/oracle-xe-21c stop
```

**Connect Via:**

sqlplus sys/<yourpassword>@localhost:1521/XEPDB1 as sysdba

**If sqlplus command is not found! Add to path:**

- nano ~/.bashrc

paste the following line in last:
```bash
#SqlPlus
export PATH=$PATH:/opt/oracle/product/21c/dbhomeXE/bin

# ORACLE_HOME
export ORACLE_HOME=/opt/oracle/product/21c/dbhomeXE

# ORACLE_SID
export ORACLE_SID=XE

#PATH
export PATH=$ORACLE_HOME/bin:$PATH
```
press ctrl + o, enter, and then ctrl+x

- source ~/.bashrc

**Now you can connect simply through:**

sqlplus sys as sysdba # It will prompt you for your password

**or connect through:**
sqlplus sys/<password>@localhost:1521/XEPDB1 as sysdba



