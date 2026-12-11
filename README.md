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
- Monitor it with Zabbix
- Document a backup and restore of the domain database
