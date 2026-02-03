# MySQL на Proxmox - Полное руководство

Детальное руководство по настройке MySQL на хосте Proxmox с доступом из виртуальных машин и контейнеров LXC.

## 📋 Содержание

- [Варианты архитектуры на Proxmox](#варианты-архитектуры-на-proxmox)
- [Установка MySQL на Proxmox хосте](#установка-mysql-на-proxmox-хосте)
- [Настройка сети в Proxmox](#настройка-сети-в-proxmox)
- [Подключение из VM/LXC](#подключение-из-vmlxc)
- [Резервное копирование](#резервное-копирование)
- [Сравнение: VM vs LXC vs Host](#сравнение-vm-vs-lxc-vs-host)

---

## 🏗️ Варианты архитектуры на Proxmox

### Вариант 1: MySQL на хосте Proxmox ⭐ **МАКСИМАЛЬНАЯ ПРОИЗВОДИТЕЛЬНОСТЬ**

**Преимущества:**
- 🚀 **Максимальная производительность** - нет overhead виртуализации
- 💾 **Прямой доступ к ZFS/LVM** - максимальная скорость I/O
- 🔧 **Централизованное управление** - одна БД для всех VM/LXC
- 💪 **Все ресурсы хоста** - нет ограничений по RAM/CPU
- 🔄 **Простые бэкапы** - доступ к системе хранения
- ⚡ **Минимальные задержки** - через внутреннюю сеть vmbr0

**Недостатки:**
- 🔌 Нужно настроить сетевой доступ
- 🛡️ Требует правильной настройки безопасности
- 📦 Нет изоляции от хоста

**Когда использовать:**
- Высоконагруженные базы данных
- Множество VM/LXC используют одну БД
- Нужна максимальная производительность

---

### Вариант 2: MySQL в LXC контейнере ⭐ **РЕКОМЕНДУЕТСЯ**

**Преимущества:**
- ⚡ **Почти как на хосте** - минимальный overhead (~5%)
- 📦 **Изоляция** - отдельная среда
- 🔄 **Простое управление** - через Proxmox GUI
- 💾 **Snapshots и backups** - встроенные инструменты Proxmox
- 🔧 **Легко мигрировать** - можно перенести на другой хост
- 🛡️ **Безопасность** - изолированная среда

**Недостатки:**
- 📊 Небольшой overhead (~5%)
- 🔧 Требует настройки контейнера

**Когда использовать:**
- Нужна изоляция и производительность
- Планируется миграция между хостами
- Хотите использовать Proxmox backup

---

### Вариант 3: MySQL в KVM виртуальной машине

**Преимущества:**
- 🔒 **Полная изоляция**
- 💿 **Любая ОС** - Windows, Linux, BSD
- 📦 **Полная совместимость**

**Недостатки:**
- 🐌 **Медленнее на 15-30%**
- 💾 **Больше overhead** - полная виртуализация
- 🔧 **Сложнее управление**

**Когда использовать:**
- Нужна полная виртуализация
- Специфические требования к ОС
- Максимальная изоляция

---

## 🔧 Установка MySQL на Proxmox хосте

### Этап 1: Подготовка Proxmox

**1.1. Проверка версии Proxmox:**
```bash
# SSH подключение к Proxmox хосту
ssh root@your-proxmox-ip

# Проверка версии
pveversion -v

# Обновление системы
apt update
apt full-upgrade -y
```

**1.2. Проверка репозиториев:**
```bash
# Отредактируйте источники (если используете бесплатную версию)
nano /etc/apt/sources.list

# Должны быть строки:
# deb http://ftp.debian.org/debian bookworm main contrib
# deb http://ftp.debian.org/debian bookworm-updates main contrib
# deb http://security.debian.org/debian-security bookworm-security main contrib

# Закомментируйте enterprise репозиторий
nano /etc/apt/sources.list.d/pve-enterprise.list
# Добавьте # перед строкой

# Добавьте no-subscription репозиторий (если его нет)
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list

# Обновите
apt update
```

### Этап 2: Установка MariaDB на Proxmox

```bash
# Установка MariaDB сервера
apt install mariadb-server mariadb-client -y

# Проверка установки
mysql --version

# Запуск службы
systemctl start mariadb
systemctl enable mariadb

# Проверка статуса
systemctl status mariadb
```

### Этап 3: Настройка безопасности

```bash
# Запуск мастера настройки
mysql_secure_installation
```

**Ответы на вопросы:**
```
Enter current password for root: [Enter - пароля нет]
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password: [НАДЕЖНЫЙ ПАРОЛЬ]
Re-enter new password: [ПОВТОР ПАРОЛЯ]
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database? [Y/n] Y
Reload privilege tables now? [Y/n] Y
```

### Этап 4: Настройка для удаленного доступа

**4.1. Редактирование конфигурации:**
```bash
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

**4.2. Найдите и измените:**
```ini
# Было:
bind-address = 127.0.0.1

# ВАРИАНТ A - Слушать на мосту Proxmox (рекомендуется):
bind-address = 0.0.0.0

# ВАРИАНТ B - Только на конкретном мосту:
bind-address = 10.0.0.1  # IP вашего vmbr0
```

**4.3. Оптимизация для Proxmox (опционально):**

Добавьте в секцию `[mysqld]`:
```ini
# Производительность
max_connections = 300
innodb_buffer_pool_size = 4G          # 50-70% RAM хоста
innodb_log_file_size = 512M
innodb_flush_log_at_trx_commit = 2    # Быстрее, но менее безопасно
innodb_flush_method = O_DIRECT        # Для ZFS/LVM

# Если используете ZFS
innodb_doublewrite = 0                # ZFS уже защищает данные
innodb_use_native_aio = 0             # Лучше для ZFS

# Логирование
log_error = /var/log/mysql/error.log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2

# Безопасность
local_infile = 0
```

**4.4. Создание директории логов:**
```bash
mkdir -p /var/log/mysql
chown mysql:mysql /var/log/mysql
chmod 755 /var/log/mysql
```

**4.5. Перезапуск MySQL:**
```bash
systemctl restart mariadb
systemctl status mariadb

# Проверка логов
tail -20 /var/log/mysql/error.log
```

### Этап 5: Настройка файрвола Proxmox

**5.1. Через веб-интерфейс Proxmox:**
1. Откройте Proxmox Web UI: `https://your-proxmox:8006`
2. Выберите `Datacenter` → `Firewall` → `Add` (или на уровне ноды)
3. Создайте правило:
   - **Direction**: IN
   - **Action**: ACCEPT
   - **Protocol**: TCP
   - **Dest. port**: 3306
   - **Source**: 10.0.0.0/24 (ваша VM/LXC сеть)
   - **Comment**: MySQL access from VMs

**5.2. Через командную строку (iptables):**
```bash
# Разрешаем MySQL для внутренней сети
iptables -A INPUT -p tcp -s 10.0.0.0/24 --dport 3306 -j ACCEPT

# Сохраняем правила
iptables-save > /etc/iptables/rules.v4

# Или если используется pve-firewall
pve-firewall compile
pve-firewall restart
```

**5.3. Проверка правил:**
```bash
iptables -L -n | grep 3306
```

### Этап 6: Создание базы данных и пользователя

```bash
# Вход в MySQL
mysql -u root -p
```

**SQL команды:**
```sql
-- Создание базы данных
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Создание пользователя для доступа из VM/LXC
-- Вариант A: Доступ из конкретной подсети
CREATE USER 'dbuser'@'10.0.0.%' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'dbuser'@'10.0.0.%';

-- Вариант B: Доступ с конкретного IP
CREATE USER 'dbuser'@'10.0.0.100' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'dbuser'@'10.0.0.100';

-- Применение изменений
FLUSH PRIVILEGES;

-- Проверка пользователей
SELECT User, Host FROM mysql.user;

-- Проверка прав
SHOW GRANTS FOR 'dbuser'@'10.0.0.%';

EXIT;
```

### Этап 7: Проверка доступности

```bash
# Проверка, что MySQL слушает на правильном порту
netstat -tlnp | grep 3306

# Должно показать:
# tcp  0  0  0.0.0.0:3306  0.0.0.0:*  LISTEN  12345/mysqld

# Или с помощью ss
ss -tlnp | grep 3306
```

---

## 🌐 Настройка сети в Proxmox

### Понимание сетевых мостов Proxmox

**Proxmox по умолчанию создает:**
- **vmbr0** - основной мост (обычно подключен к физической сети)
- IP хоста на vmbr0: обычно 10.0.0.1 или 192.168.1.1

**Проверка конфигурации:**
```bash
# Просмотр сетевых интерфейсов
ip addr show

# Просмотр конфигурации
cat /etc/network/interfaces

# Типичная конфигурация:
# auto vmbr0
# iface vmbr0 inet static
#     address 10.0.0.1/24
#     bridge-ports eno1
#     bridge-stp off
#     bridge-fd 0
```

### Вариант 1: Использование vmbr0 (основной мост)

**Это самый простой вариант - VM/LXC в той же сети, что и хост.**

**Для VM:**
1. В Proxmox Web UI → выберите VM
2. `Hardware` → `Network Device`
3. `Bridge`: vmbr0
4. `VLAN Tag`: пусто (или ваш VLAN)

**Настройка сети в VM/LXC:**
```bash
# Статический IP в той же подсети
# Например, если хост 10.0.0.1, то VM может быть 10.0.0.100

# В CentOS 8 (в VM):
nmcli con mod eth0 ipv4.addresses 10.0.0.100/24
nmcli con mod eth0 ipv4.gateway 10.0.0.1
nmcli con mod eth0 ipv4.dns "8.8.8.8"
nmcli con mod eth0 ipv4.method manual
nmcli con up eth0

# Проверка
ip addr show eth0
ping -c 4 10.0.0.1  # Ping хоста
```

### Вариант 2: Отдельная внутренняя сеть (NAT)

**Создание отдельного моста для VM:**

```bash
# Редактируем сетевую конфигурацию Proxmox
nano /etc/network/interfaces

# Добавляем новый мост для внутренней сети
auto vmbr1
iface vmbr1 inet static
    address 192.168.100.1/24
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    post-up echo 1 > /proc/sys/net/ipv4/ip_forward
    post-up iptables -t nat -A POSTROUTING -s 192.168.100.0/24 -o vmbr0 -j MASQUERADE
    post-down iptables -t nat -D POSTROUTING -s 192.168.100.0/24 -o vmbr0 -j MASQUERADE

# Применяем изменения
ifreload -a

# Или перезагружаем сеть
systemctl restart networking
```

**Проверка:**
```bash
ip addr show vmbr1
```

**Подключение VM к vmbr1:**
1. Proxmox Web UI → VM → Hardware → Network Device
2. Bridge: vmbr1

**В VM настраиваем IP из новой подсети:**
```bash
nmcli con mod eth0 ipv4.addresses 192.168.100.10/24
nmcli con mod eth0 ipv4.gateway 192.168.100.1
nmcli con mod eth0 ipv4.dns "8.8.8.8"
nmcli con mod eth0 ipv4.method manual
nmcli con up eth0
```

### Вариант 3: VLAN сегментация

**Если нужна изоляция через VLAN:**

```bash
nano /etc/network/interfaces

# Добавляем VLAN на vmbr0
auto vmbr0.10
iface vmbr0.10 inet static
    address 10.10.0.1/24
    vlan-raw-device vmbr0

ifreload -a
```

---

## 🔌 Подключение из VM/LXC к MySQL на хосте

### Из LXC контейнера

**1. Установка MySQL клиента в LXC:**

```bash
# Для Debian/Ubuntu LXC
apt update
apt install mariadb-client -y

# Для CentOS/Rocky LXC
dnf install mysql -y
```

**2. Узнайте IP шлюза (это IP хоста Proxmox):**
```bash
# В LXC контейнере
ip route | grep default

# Обычно это 10.0.0.1 или IP vmbr0 на хосте
```

**3. Подключение:**
```bash
# Подключение к MySQL на хосте
mysql -h 10.0.0.1 -u dbuser -p zabbix

# Успешное подключение:
# Welcome to the MariaDB monitor...
```

### Из KVM виртуальной машины (CentOS 8)

```bash
# Установка клиента
dnf install mysql -y

# Подключение
mysql -h 10.0.0.1 -u dbuser -p zabbix
```

### Примеры для приложений

**PHP в LXC:**
```php
<?php
$host = '10.0.0.1';  // IP хоста Proxmox
$db = 'zabbix';
$user = 'dbuser';
$pass = 'StrongPassword123!';

$conn = new mysqli($host, $user, $pass, $db);
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
echo "Connected successfully!";
?>
```

**Python:**
```python
import pymysql

conn = pymysql.connect(
    host='10.0.0.1',
    user='dbuser',
    password='StrongPassword123!',
    database='zabbix'
)
print("Connected to MySQL!")
conn.close()
```

**Node.js:**
```javascript
const mysql = require('mysql2');

const connection = mysql.createConnection({
  host: '10.0.0.1',
  user: 'dbuser',
  password: 'StrongPassword123!',
  database: 'zabbix'
});

connection.connect((err) => {
  if (err) throw err;
  console.log('Connected to MySQL!');
});
```

---

## 💾 Резервное копирование на Proxmox

### Метод 1: Бэкап на хосте Proxmox

**1.1. Создание скрипта бэкапа:**

```bash
# Создаем директорию
mkdir -p /var/backups/mysql
chmod 755 /var/backups/mysql

# Создаем скрипт
nano /usr/local/bin/mysql_backup.sh
```

**Скрипт:**
```bash
#!/bin/bash

BACKUP_DIR="/var/backups/mysql"
DATE=$(date +%Y%m%d_%H%M%S)
MYSQL_USER="root"
MYSQL_PASS="your_root_password"
DATABASE="zabbix"
RETENTION_DAYS=7

# Создание бэкапа
mysqldump -u $MYSQL_USER -p$MYSQL_PASS \
    --single-transaction \
    --quick \
    --lock-tables=false \
    $DATABASE | gzip > $BACKUP_DIR/${DATABASE}_$DATE.sql.gz

# Проверка
if [ $? -eq 0 ]; then
    echo "[$(date)] Backup successful: ${DATABASE}_$DATE.sql.gz"
    
    # Удаление старых бэкапов
    find $BACKUP_DIR -name "${DATABASE}_*.sql.gz" -mtime +$RETENTION_DAYS -delete
    echo "[$(date)] Old backups deleted"
else
    echo "[$(date)] ERROR: Backup failed!" >&2
    exit 1
fi
```

```bash
chmod +x /usr/local/bin/mysql_backup.sh
```

**1.2. Автоматизация через cron:**
```bash
crontab -e

# Ежедневный бэкап в 2:00
0 2 * * * /usr/local/bin/mysql_backup.sh >> /var/log/mysql_backup.log 2>&1
```

### Метод 2: Использование Proxmox Backup Server

**Если у вас есть PBS (Proxmox Backup Server):**

```bash
# Скрипт для отправки бэкапа в PBS
nano /usr/local/bin/mysql_to_pbs.sh
```

```bash
#!/bin/bash

BACKUP_FILE="/tmp/mysql_backup_$(date +%Y%m%d_%H%M%S).sql.gz"
PBS_SERVER="pbs.local:8007"
PBS_DATASTORE="backup"

# Создание бэкапа
mysqldump -u root -pPASSWORD zabbix | gzip > $BACKUP_FILE

# Отправка в PBS (требует настройки PBS)
proxmox-backup-client backup \
    mysql.img:$BACKUP_FILE \
    --repository $PBS_SERVER:$PBS_DATASTORE

rm -f $BACKUP_FILE
```

### Метод 3: Синхронизация на удаленный сервер

```bash
# Синхронизация бэкапов на удаленный сервер
rsync -avz /var/backups/mysql/ user@remote-server:/backups/proxmox-mysql/
```

---

## 🚀 Альтернатива: MySQL в LXC контейнере

### Создание LXC для MySQL

**1. Через Proxmox Web UI:**

1. `Create CT` (Create Container)
2. **General:**
   - Hostname: mysql-server
   - Password: [установите пароль]
3. **Template:**
   - Storage: local
   - Template: debian-12-standard (или ubuntu)
4. **Root Disk:**
   - Storage: local-lvm
   - Size: 20 GB (или больше для БД)
5. **CPU:**
   - Cores: 2-4
6. **Memory:**
   - Memory: 4096 MB
   - Swap: 2048 MB
7. **Network:**
   - Bridge: vmbr0
   - IPv4: Static
   - IP: 10.0.0.50/24
   - Gateway: 10.0.0.1
   - DNS: 8.8.8.8

**2. Запуск и настройка LXC:**

```bash
# Запустите контейнер
pct start 100  # где 100 - ID контейнера

# Войдите в контейнер
pct enter 100

# Обновление и установка MySQL
apt update
apt upgrade -y
apt install mariadb-server -y

# Настройка как описано выше
mysql_secure_installation

# Настройка для удаленного доступа
nano /etc/mysql/mariadb.conf.d/50-server.cnf
# bind-address = 0.0.0.0

systemctl restart mariadb
```

**3. Преимущества LXC подхода:**
- ✅ Изоляция от хоста
- ✅ Простое резервное копирование через Proxmox
- ✅ Snapshots за секунды
- ✅ Легкая миграция между хостами
- ✅ Производительность почти как на хосте (~95%)

---

## 📊 Сравнение: VM vs LXC vs Host

| Характеристика | Host Proxmox | LXC | KVM VM |
|---------------|--------------|-----|--------|
| **Производительность** | 100% | 95% | 70-85% |
| **Изоляция** | ❌ Нет | ✅ Средняя | ✅✅ Полная |
| **Backup Proxmox** | ❌ Нет | ✅ Да | ✅ Да |
| **Snapshots** | ❌ Нет | ✅ Мгновенные | ✅ Быстрые |
| **Миграция** | ❌ Нет | ✅ Live | ✅ Live |
| **Использование RAM** | Прямое | +50-100MB | +512MB+ |
| **Время запуска** | - | 2-5 сек | 30-60 сек |
| **Сложность настройки** | Низкая | Средняя | Высокая |
| **Рекомендуется для** | Максимум производительности | Баланс | Полная изоляция |

---

## 🔍 Устранение проблем

### Проблема: Не могу подключиться из VM/LXC

```bash
# На хосте Proxmox:

# 1. Проверьте, что MySQL слушает нужный интерфейс
netstat -tlnp | grep 3306

# 2. Проверьте файрвол
iptables -L -n | grep 3306

# 3. Проверьте сетевую связность
# В VM/LXC:
ping 10.0.0.1

# 4. Проверьте пользователя MySQL
mysql -u root -p
SELECT User, Host FROM mysql.user;
```

### Проблема: Медленная работа на ZFS

```bash
# Оптимизация MySQL для ZFS
nano /etc/mysql/mariadb.conf.d/50-server.cnf

# Добавьте:
innodb_doublewrite = 0
innodb_use_native_aio = 0
innodb_flush_method = O_DIRECT
```

### Проблема: MySQL не запускается

```bash
# Проверка логов
tail -50 /var/log/mysql/error.log

# Проверка конфигурации
mysqld --verbose --help --log-bin-index=/tmp/tmp.index 2>&1 | grep -i error

# Переинициализация (ВНИМАНИЕ: удалит данные!)
systemctl stop mariadb
rm -rf /var/lib/mysql/*
mysql_install_db --user=mysql
systemctl start mariadb
```

---

## 📝 Рекомендации для Proxmox

1. **Используйте LXC для баланса** - производительность + изоляция
2. **ZFS + MySQL** - настройте параметры правильно
3. **Регулярные бэкапы** - используйте встроенные инструменты Proxmox
4. **Мониторинг** - настройте Prometheus + Grafana в LXC
5. **Snapshots перед изменениями** - создавайте snapshot перед UPDATE
6. **Отдельное хранилище** - выделите отдельный диск/пул для MySQL данных

---

## 📄 Лицензия

MIT License

## 🤝 Поддержка

Вопросы и проблемы - создавайте issue на GitHub
