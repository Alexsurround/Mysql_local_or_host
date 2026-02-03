# MySQL Backup & Recovery Solutions

Comprehensive guide for MySQL/MariaDB backup strategies in VirtualBox environments (CentOS 8 guest + Debian 10 host).

## 📋 Table of Contents

- [Architecture Options](#architecture-options)
- [Backup Methods](#backup-methods)
- [Auto-Recovery System](#auto-recovery-system)
- [Performance Comparison](#performance-comparison)
- [Quick Start](#quick-start)

---

## 🏗️ Architecture Options

### Option 1: MySQL on Host (Debian 10) ⭐ **RECOMMENDED**

**Pros:**
- 🚀 20-30% better I/O performance
- 💪 Direct hardware access
- 🔄 Simplified backup management
- 💾 More available resources
- ⚡ No virtualization overhead

**Cons:**
- 🌐 Network latency (1-2ms in Host-Only network)
- 🔌 Requires remote access configuration

**Setup:**
```bash
# On Debian (host)
sudo apt install mariadb-server -y
sudo mysql_secure_installation

# Configure for remote access
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
# Change: bind-address = 0.0.0.0

sudo systemctl restart mariadb

# Create user for VM access
mysql -u root -p
CREATE USER 'dbuser'@'192.168.%.%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON your_db.* TO 'dbuser'@'192.168.%.%';
FLUSH PRIVILEGES;
```

### Option 2: MySQL in Guest (CentOS 8)

**Pros:**
- 📦 Complete isolation
- 🔒 Enhanced security through virtualization

**Cons:**
- 🐌 10-30% slower performance
- 💾 Additional I/O overhead
- 🔄 Complex backup procedures

---

## 💾 Backup Methods

### Method 1: SSH + rsync ⭐ **MOST RELIABLE**

**Complexity:** Medium | **Security:** ⭐⭐⭐⭐⭐ | **Speed:** ⭐⭐⭐⭐

#### Setup on Host (Debian):
```bash
# Generate SSH key
ssh-keygen -t rsa -b 4096 -f ~/.ssh/vm_backup_key -N ""

# Create backup directory
mkdir -p /backup/mysql-vm
```

#### Setup on Guest (CentOS):
```bash
# Create backup user
sudo useradd -m backup_user
sudo mkdir -p /home/backup_user/.ssh

# Add host's public key
sudo nano /home/backup_user/.ssh/authorized_keys
# (paste public key from host)

sudo chown -R backup_user:backup_user /home/backup_user/.ssh
sudo chmod 700 /home/backup_user/.ssh
sudo chmod 600 /home/backup_user/.ssh/authorized_keys

# Create backup script
sudo nano /usr/local/bin/mysql_backup.sh
```

**Backup Script:**
```bash
#!/bin/bash
BACKUP_DIR="/backup/mysql"
DATE=$(date +%Y%m%d_%H%M%S)
MYSQL_USER="root"
MYSQL_PASS="password"
DB_NAME="database"

mysqldump -u $MYSQL_USER -p$MYSQL_PASS $DB_NAME | gzip > $BACKUP_DIR/backup_$DATE.sql.gz
find $BACKUP_DIR -name "*.sql.gz" -mtime +7 -delete
```

```bash
sudo chmod +x /usr/local/bin/mysql_backup.sh
```

#### Sync Script on Host:
```bash
#!/bin/bash
rsync -avz -e "ssh -i ~/.ssh/vm_backup_key" \
    backup_user@192.168.56.101:/backup/mysql/ \
    /backup/mysql-vm/
```

#### Cron Jobs:
```bash
# On CentOS (daily at 2 AM)
0 2 * * * /usr/local/bin/mysql_backup.sh

# On Debian (daily at 3 AM)
0 3 * * * /home/user/sync_vm_backup.sh
```

---

### Method 2: VirtualBox Shared Folder ⭐ **EASIEST**

**Complexity:** Low | **Security:** ⭐⭐⭐ | **Speed:** ⭐⭐⭐⭐⭐

#### Setup:
1. VirtualBox → VM Settings → Shared Folders → Add
2. Folder Path: `/backup/mysql-vm` (on host)
3. Folder Name: `mysql_backup`
4. ✅ Auto-mount, Make Permanent

#### On CentOS:
```bash
# Install Guest Additions
sudo dnf install gcc kernel-devel kernel-headers dkms make bzip2 perl -y
# Insert Guest Additions CD from VirtualBox menu
sudo mount /dev/cdrom /mnt
sudo /mnt/VBoxLinuxAdditions.run
sudo reboot

# Mount shared folder
sudo mkdir -p /mnt/backup
sudo mount -t vboxsf mysql_backup /mnt/backup

# Auto-mount
echo "mysql_backup /mnt/backup vboxsf defaults 0 0" | sudo tee -a /etc/fstab
```

**Backup Script:**
```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
mysqldump -u root -pPASSWORD database | gzip > /mnt/backup/backup_$DATE.sql.gz
find /mnt/backup -name "*.sql.gz" -mtime +7 -delete
```

---

### Method 3: NFS

**Complexity:** Medium | **Security:** ⭐⭐⭐ | **Speed:** ⭐⭐⭐⭐

#### On Debian (NFS Server):
```bash
sudo apt install nfs-kernel-server -y
sudo mkdir -p /backup/mysql-vm
echo "/backup/mysql-vm 192.168.56.0/24(rw,sync,no_subtree_check,no_root_squash,insecure)" | sudo tee -a /etc/exports
sudo exportfs -ra
sudo systemctl restart nfs-server
```

#### On CentOS (NFS Client):
```bash
sudo dnf install nfs-utils -y
sudo mkdir -p /mnt/nfs-backup
sudo mount 192.168.56.1:/backup/mysql-vm /mnt/nfs-backup

# Auto-mount
echo "192.168.56.1:/backup/mysql-vm /mnt/nfs-backup nfs defaults 0 0" | sudo tee -a /etc/fstab
```

**Backup directly to NFS:**
```bash
mysqldump -u root -pPASSWORD database | gzip > /mnt/nfs-backup/backup_$(date +%Y%m%d_%H%M%S).sql.gz
```

---

## 🔄 Auto-Recovery System

Automatic MySQL recovery on crash with backup restoration.

### Installation:

1. **Create recovery script:**
```bash
sudo nano /usr/local/bin/mysql_auto_restore.sh
```

2. **Configure parameters:**
```bash
BACKUP_FILE="/path/to/backup.sql"
DATABASE_NAME="your_database"
MYSQL_ROOT_PASSWORD="your_password"
```

3. **Make executable:**
```bash
sudo chmod +x /usr/local/bin/mysql_auto_restore.sh
```

4. **Create systemd service:**
```bash
sudo nano /etc/systemd/system/mysql-monitor.service
```

```ini
[Unit]
Description=MySQL Auto-Restore Monitor
After=mariadb.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/mysql_auto_restore.sh
```

5. **Create systemd timer:**
```bash
sudo nano /etc/systemd/system/mysql-monitor.timer
```

```ini
[Unit]
Description=MySQL Monitor Timer

[Timer]
OnBootSec=2min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

6. **Enable monitoring:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable mysql-monitor.timer
sudo systemctl start mysql-monitor.timer
```

### Monitoring:
```bash
# Check timer status
sudo systemctl status mysql-monitor.timer

# View logs
sudo tail -f /var/log/mysql_auto_restore.log
sudo journalctl -u mysql-monitor.service -f
```

---

## 📊 Performance Comparison

| Metric | Host MySQL | Guest MySQL | Difference |
|--------|-----------|-------------|-----------|
| I/O Speed | 100% | 70-80% | +20-30% |
| CPU Performance | 100% | 85-90% | +10-15% |
| Network Latency | 1-2ms | 0ms | +1-2ms |
| **Overall** | **⭐⭐⭐⭐⭐** | **⭐⭐⭐⭐** | **+15-25%** |

---

## 🚀 Quick Start

### For MySQL on Host (Recommended):

```bash
# 1. Install MySQL on Debian
sudo apt install mariadb-server -y

# 2. Configure remote access
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
# Set: bind-address = 0.0.0.0

# 3. Create user
mysql -u root -p
CREATE USER 'dbuser'@'192.168.%.%' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON mydb.* TO 'dbuser'@'192.168.%.%';

# 4. Setup backups on host
mysqldump -u root -p mydb | gzip > /backup/mysql_$(date +%Y%m%d).sql.gz
```

### For MySQL in Guest + SSH Backup:

```bash
# 1. Generate SSH key on host
ssh-keygen -t rsa -f ~/.ssh/vm_backup_key

# 2. Setup backup user on guest
sudo useradd -m backup_user
# Add SSH key to authorized_keys

# 3. Create backup script on guest
# (see Method 1 above)

# 4. Setup rsync on host
# (see Method 1 above)

# 5. Setup cron jobs on both systems
```

### For Shared Folder (Easiest):

```bash
# 1. Setup shared folder in VirtualBox
# 2. Install Guest Additions in CentOS
# 3. Mount shared folder
# 4. Create backup script pointing to /mnt/backup
```

---

## 🔧 Troubleshooting

### MySQL Won't Start
```bash
# Check logs
sudo tail -100 /var/log/mariadb/mariadb.log

# Check for corrupted InnoDB
sudo rm -rf /var/lib/mysql/*
sudo mysql_install_db --user=mysql
sudo systemctl start mariadb
```

### NFS Access Denied
```bash
# On server
sudo exportfs -ra
sudo systemctl restart nfs-server

# Check exports
sudo showmount -e localhost

# On client
showmount -e SERVER_IP
```

### Shared Folder Not Mounting
```bash
# Reinstall Guest Additions
# Check VirtualBox settings
# Verify folder name matches mount command
```

---

## 📝 Best Practices

1. **Test backups regularly** - Verify restoration works
2. **Keep multiple backup copies** - Use 7-day rotation
3. **Monitor backup logs** - Setup alerts for failures
4. **Compress backups** - Use gzip to save space
5. **Secure credentials** - Use MySQL config files instead of command-line passwords
6. **Document your setup** - Keep notes on configuration

---

## 📄 License

MIT License - Feel free to use and modify

## 🤝 Contributing

Pull requests welcome! Please test your changes before submitting.

---

## 📞 Support

For issues and questions, please open a GitHub issue.
