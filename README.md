# Samba AD Lab

A small Active Directory domain built on Ubuntu Server with Samba 4, plus an SMB file share and a Windows client that logs in with a domain account.

No Windows Server licence. Runs on one laptop in VirtualBox.

## What it does

- `dc1.corp.lab` is the domain controller (realm `CORP.LAB`)
- It runs its own DNS, so machines find the domain by name
- Users: `testuser`, `ahmed`, `mona` — group: `IT-Staff`
- Share `[IT]` on `/srv/samba/IT`, only for `IT-Staff`
- A Windows 11 machine opens `\\192.168.56.101\IT` as `CORP\ahmed` and writes files there

## Network

Two adapters on the VM:

- **NAT** — internet for `apt`, plus SSH forwarded to `127.0.0.1:2222`
- **Host-Only** (`192.168.56.0/24`) — the lab network. Server is `192.168.56.101`. SMB never touches the real LAN.

```
Windows 11 host  192.168.56.1
        |
        | host-only
        |
dc1.corp.lab     192.168.56.101  (Ubuntu Server, Samba AD DC)
        |
        | NAT
        |
     internet
```

## Setup

### 1. Install packages

```bash
sudo apt update
sudo apt install -y samba smbclient winbind samba-ad-provision samba-ad-dc ldb-tools dnsutils
```

`samba-ad-provision` is separate from `samba` on Ubuntu 24.04 and newer. Without it the provision step fails looking for schema files.

### 2. Stop the default Samba services

```bash
sudo systemctl stop smbd nmbd winbind
sudo systemctl disable smbd nmbd winbind
```

The stock file server conflicts with the AD DC on the same ports.

### 3. Free port 53

The DC has to own DNS on port 53.

```bash
sudo systemctl stop systemd-resolved
sudo systemctl disable systemd-resolved
sudo rm -f /etc/resolv.conf
echo 'nameserver 127.0.0.1' | sudo tee /etc/resolv.conf
```

### 4. Provision the domain

```bash
sudo rm -f /etc/samba/smb.conf
sudo samba-tool domain provision --realm=CORP.LAB --domain=CORP \
  --server-role=dc --dns-backend=SAMBA_INTERNAL --adminpass='<STRONG-PASSWORD>'
```

Use `--server-role=dc`. The interactive prompt rejects a bare `dc` and asks for the full role name.

### 5. Start the DC

```bash
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
sudo samba-tool domain level show
```

### 6. Create users and a group

```bash
sudo samba-tool user create ahmed '<PASSWORD>'
sudo samba-tool user create mona  '<PASSWORD>'
sudo samba-tool group add IT-Staff
sudo samba-tool group addmembers IT-Staff ahmed,mona
```

### 7. Create the share

```bash
sudo mkdir -p /srv/samba/IT
sudo groupadd IT-Staff
```

Add the share to `/etc/samba/smb.conf`:

```ini
[IT]
   path = /srv/samba/IT
   read only = no
   valid users = @IT-Staff
```

Restart:

```bash
sudo systemctl stop samba-ad-dc
sudo pkill -9 smbd
sudo rm -f /run/samba/*.pid
sudo systemctl start samba-ad-dc
```

## Verify each layer

```bash
# DNS
host -t SRV _ldap._tcp.corp.lab 127.0.0.1
host -t A dc1.corp.lab 127.0.0.1

# directory
sudo samba-tool user list

# share, from the server itself
smbclient //localhost/IT -U ahmed%'<PASSWORD>' -c 'ls'

# listening
sudo ss -tlnp | grep 445
```

From Windows: `\\192.168.56.101\IT`, user `CORP\ahmed`.

Ping only proves the host is up. To test the share port, use `Test-NetConnection 192.168.56.101 -Port 445` — if that fails, the problem is network, not the password.

## Problems I hit

| Symptom | Cause | Fix |
| --- | --- | --- |
| `provision` fails: `File [...] not found` | `samba-ad-provision` not installed | install the package |
| `Unable to load modules for secrets.ldb` | LDB modules not found | install `samba-ad-dc ldb-tools`, set `LDB_MODULES_PATH=/usr/lib/x86_64-linux-gnu/samba/ldb` |
| `samba-ad-dc` exits on start | stock `smbd`/`nmbd`/`winbind` still running | stop and disable them |
| `NT_STATUS_ADDRESS_ALREADY_ASSOCIATED` on `0.0.0.0:53` | `systemd-resolved` holds port 53 | disable it, point `resolv.conf` at `127.0.0.1` |
| service dead after `systemctl restart` | stale `smbd` pid file | stop, `pkill smbd`, remove `/run/samba/*.pid`, start |
| `chown: invalid group: IT-Staff` | AD group has no Unix group mapping | `net groupmap add`, or use POSIX ACLs |
| Explorer asks for the password again and again | actually a network/port problem, not credentials | confirm TCP 445 first |

## Known limitation

The share directory is `2777` right now. That is a lab shortcut, not real access control: `valid users = @IT-Staff` keeps other accounts out at the Samba layer, but the filesystem itself is world-writable.

To do it properly: map the AD group to a Unix group, or set POSIX ACLs with `setfacl`, then prove both cases — `ahmed` can write, `mona` is refused.

## Next steps

- Join a Windows client to the domain properly (`djoin` / `Add-Computer`)
- Add a second DC for redundancy
- Document a backup and restore of the domain database

## Monitoring with Zabbix

Second stage, same VM. Zabbix watches the domain controller.

### 1. Swap

2 GB of RAM is not enough for Samba AD plus MariaDB plus Zabbix. Add swap first:

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### 2. Packages

```bash
sudo apt install -y mariadb-server zabbix-server-mysql zabbix-frontend-php php-mysql
```

`zabbix-apache-conf` and `zabbix-sql-scripts` do not exist on this Ubuntu release. The Apache config now ships inside `zabbix-frontend-php` and the database schema ships inside `zabbix-server-mysql`.

### 3. Database

```bash
sudo systemctl enable --now mariadb
sudo mysql -e "CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;"
sudo mysql -e "CREATE USER 'zabbix'@'localhost' IDENTIFIED BY '<PASSWORD>';"
sudo mysql -e "GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';"
sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 1;"

zcat /usr/share/zabbix-server-mysql/schema.sql.gz | sudo mysql zabbix
zcat /usr/share/zabbix-server-mysql/images.sql.gz | sudo mysql zabbix
zcat /usr/share/zabbix-server-mysql/data.sql.gz | sudo mysql zabbix
```

Check it landed:

```bash
sudo mysql zabbix -e "SHOW TABLES;" | head
```

### 4. Server and PHP

```bash
sudo sed -i 's/^# DBPassword=.*/DBPassword=<PASSWORD>/' /etc/zabbix/zabbix_server.conf
sudo systemctl enable --now zabbix-server
sudo a2enconf zabbix-frontend-php
sudo systemctl restart apache2
```

The setup wizard refuses to run until PHP limits are raised:

```bash
sudo sh -c 'for f in /etc/php/*/apache2/php.ini; do sed -i "s/^post_max_size = .*/post_max_size = 16M/; s/^max_execution_time = .*/max_execution_time = 300/; s/^max_input_time = .*/max_input_time = 300/" "$f"; done'
sudo systemctl restart apache2
```

### 5. Frontend

Open `http://192.168.56.101/zabbix` and walk the wizard. Database type **MySQL**, host `localhost`, port `0`, database `zabbix`, the user created above.

If the wizard cannot write its config file, download the generated file and place it by hand:

```bash
sudo chown www-data:www-data /etc/zabbix/zabbix.conf.php
```

Log in as `Admin` with password `zabbix`, then change it.

### 6. Monitor the domain controller

```bash
sudo apt install -y zabbix-agent2
sudo systemctl enable --now zabbix-agent2
```

In the web UI: **Data collection → Hosts → Create host**.

- Host name: `dc1`
- Host group: `Linux servers`
- Template: `Linux by Zabbix agent`
- Agent interface: `127.0.0.1`, port `10050`

The host turns green within a minute. Both `dc1` and `Zabbix server` should show as available, with items, triggers and graphs populated.

## Zabbix problems I hit

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Unable to locate package zabbix-apache-conf` / `zabbix-sql-scripts` | package layout differs on this release | install without them |
| Wizard only offers PostgreSQL | `php-mysql` not installed | install it and restart Apache |
| `Access denied for user 'root'@'localhost'` | user field left as `root` | use the `zabbix` database user |
| `Unable to create the configuration file` | `/etc/zabbix/web` missing or wrong owner | create it and `chown www-data` |
| HTTP 500 after writing the config | a stray line inside the PHP file | remove it, restart Apache |
| Deprecation warnings on the dashboard | Zabbix not fully adapted to PHP 8.5 | cosmetic, ignore |
