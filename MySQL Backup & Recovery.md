# MySQL Backup & Recovery - Решения для резервного копирования

Полное руководство по стратегиям резервного копирования MySQL/MariaDB в среде VirtualBox (CentOS 8 гостевая + Debian 10 хост).

## 📋 Содержание

- [Варианты архитектуры](#варианты-архитектуры)
- [Детальная настройка MySQL на хосте](#детальная-настройка-mysql-на-хосте-debian-10)
- [Настройка сети VirtualBox](#настройка-сети-virtualbox)
- [Методы резервного копирования](#методы-резервного-копирования)
- [Система автовосстановления](#система-автовосстановления)
- [Сравнение производительности](#сравнение-производительности)

---

## 🏗️ Варианты архитектуры

### Вариант 1: MySQL на хосте (Debian 10) ⭐ **РЕКОМЕНДУЕТСЯ**

**Преимущества:**
- 🚀 На 20-30% быстрее операции ввода-вывода
- 💪 Прямой доступ к аппаратуре (без слоя виртуализации)
- 🔄 Упрощенное управление резервными копиями
- 💾 Больше доступных ресурсов (вся RAM и CPU хоста)
- ⚡ Отсутствие накладных расходов виртуализации
- 🛡️ Выше надежность (не зависит от состояния VM)
- 🔧 Проще администрирование (один сервер вместо двух)

**Недостатки:**
- 🌐 Сетевая задержка 1-2ms (минимальная в Host-Only сети)
- 🔌 Требуется настройка удаленного доступа

### Вариант 2: MySQL в гостевой системе (CentOS 8)

**Преимущества:**
- 📦 Полная изоляция
- 🔒 Повышенная безопасность через виртуализацию

**Недостатки:**
- 🐌 На 10-30% медленнее
- 💾 Дополнительные накладные расходы на I/O
- 🔄 Сложные процедуры резервного копирования

---

## 🔧 Детальная настройка MySQL на хосте (Debian 10)

### Этап 1: Установка MySQL/MariaDB на Debian

```bash
# Обновляем список пакетов
sudo apt update

# Устанавливаем MariaDB сервер и клиент
sudo apt install mariadb-server mariadb-client -y

# Проверяем версию
mysql --version
# Должно показать: mysql  Ver 15.1 Distrib 10.x.x-MariaDB

# Запускаем службу
sudo systemctl start mariadb

# Добавляем в автозагрузку
sudo systemctl enable mariadb

# Проверяем статус
sudo systemctl status mariadb
```

**Ожидаемый вывод статуса:**
```
● mariadb.service - MariaDB database server
   Loaded: loaded (/lib/systemd/system/mariadb.service; enabled)
   Active: active (running) since ...
```

### Этап 2: Начальная настройка безопасности

```bash
# Запускаем интерактивный мастер настройки
sudo mysql_secure_installation
```

**Ответы на вопросы мастера:**

```
Enter current password for root: [нажмите Enter - пароля пока нет]

Set root password? [Y/n] Y
New password: [введите НАДЕЖНЫЙ пароль, запишите его!]
Re-enter new password: [повторите пароль]

Remove anonymous users? [Y/n] Y
  ↑ Удаляет анонимных пользователей (повышает безопасность)

Disallow root login remotely? [Y/n] Y
  ↑ Запрещает root подключаться удаленно (безопасность)

Remove test database? [Y/n] Y
  ↑ Удаляет тестовую базу данных

Reload privilege tables now? [Y/n] Y
  ↑ Применяет все изменения
```

### Этап 3: Настройка для удаленного доступа

**3.1. Редактируем главный конфигурационный файл:**

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

**3.2. Находим секцию `[mysqld]` и строку:**
```ini
bind-address = 127.0.0.1
```

**3.3. Изменяем на один из вариантов:**

**Вариант A - Доступ только из VM сети (РЕКОМЕНДУЕТСЯ):**
```ini
# Замените на IP вашего хоста в VirtualBox сети
bind-address = 192.168.12.245
```

**Вариант B - Доступ со всех интерфейсов:**
```ini
bind-address = 0.0.0.0
```

**3.4. Опционально - Оптимизация производительности:**

Добавьте в секцию `[mysqld]` (после bind-address):
```ini
# Производительность
max_connections = 200
innodb_buffer_pool_size = 1G       # 50-70% от RAM хоста
innodb_log_file_size = 256M
query_cache_size = 64M
query_cache_type = 1

# Логирование (для отладки)
log_error = /var/log/mysql/error.log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2
```

**3.5. Создаем директорию для логов:**
```bash
sudo mkdir -p /var/log/mysql
sudo chown mysql:mysql /var/log/mysql
```

**3.6. Сохраняем файл:**
- Нажмите `Ctrl + O` (сохранить)
- Нажмите `Enter`
- Нажмите `Ctrl + X` (выйти)

**3.7. Перезапускаем MySQL:**
```bash
sudo systemctl restart mariadb

# Проверяем, что запустился без ошибок
sudo systemctl status mariadb

# Проверяем логи на наличие ошибок
sudo tail -20 /var/log/mysql/error.log
```

### Этап 4: Создание базы данных и пользователя для VM

**4.1. Входим в MySQL консоль:**
```bash
sudo mysql -u root -p
# Введите пароль root, который установили ранее
```

**4.2. Создаем базу данных:**
```sql
-- Создаем базу с поддержкой UTF-8
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Проверяем, что создалась
SHOW DATABASES;
```

**4.3. Создаем пользователя для доступа из VM:**

**Вариант A - Доступ с конкретного IP VM (безопаснее):**
```sql
-- Замените 192.168.12.XXX на IP вашей CentOS VM
CREATE USER 'zabbix_user'@'192.168.12.100' IDENTIFIED BY 'Strong_Password_123!';

-- Даем все права на базу zabbix
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix_user'@'192.168.12.100';
```

**Вариант B - Доступ с любого IP из подсети (удобнее):**
```sql
-- Разрешает доступ с любого 192.168.12.X
CREATE USER 'zabbix_user'@'192.168.12.%' IDENTIFIED BY 'Strong_Password_123!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix_user'@'192.168.12.%';
```

**4.4. Применяем изменения:**
```sql
FLUSH PRIVILEGES;
```

**4.5. Проверяем созданного пользователя:**
```sql
-- Смотрим список пользователей
SELECT User, Host FROM mysql.user;

-- Проверяем права пользователя
SHOW GRANTS FOR 'zabbix_user'@'192.168.12.%';
```

**4.6. Выходим из MySQL:**
```sql
EXIT;
```

### Этап 5: Настройка файрвола на Debian

**5.1. Если используется UFW:**
```bash
# Проверяем статус
sudo ufw status

# Разрешаем MySQL для VM сети
sudo ufw allow from 192.168.12.0/24 to any port 3306

# Проверяем правила
sudo ufw status numbered
```

**5.2. Если используется iptables:**
```bash
# Добавляем правило
sudo iptables -A INPUT -p tcp -s 192.168.12.0/24 --dport 3306 -j ACCEPT

# Сохраняем правила
sudo iptables-save > /etc/iptables/rules.v4

# Просмотр правил
sudo iptables -L -n
```

**5.3. Если файрвол не настроен (для тестирования):**
```bash
# Временно отключить (НЕ рекомендуется для production!)
sudo ufw disable
```

### Этап 6: Проверка доступности MySQL с хоста

```bash
# Проверяем, что MySQL слушает на правильном порту
sudo netstat -tlnp | grep 3306

# Должно показать:
# tcp  0  0  0.0.0.0:3306  0.0.0.0:*  LISTEN  1234/mysqld
# или
# tcp  0  0  192.168.12.245:3306  0.0.0.0:*  LISTEN  1234/mysqld

# Проверяем подключение локально
mysql -u zabbix_user -p -h 192.168.12.245 zabbix
# Введите пароль пользователя
```

---

## 🌐 Настройка сети VirtualBox

### Вариант 1: Host-Only Network (Рекомендуется)

Этот вариант создает изолированную сеть между хостом и VM.

**1.1. Создание Host-Only адаптера (в VirtualBox на хосте):**

```bash
# Открываем VirtualBox Manager
# Файл → Настройки → Сеть → Виртуальные сети хоста

# Или через командную строку:
VBoxManage hostonlyif create
VBoxManage hostonlyif ipconfig vboxnet0 --ip 192.168.56.1 --netmask 255.255.255.0
```

**В графическом интерфейсе VirtualBox:**
1. Откройте VirtualBox
2. `Файл` → `Инструменты` → `Менеджер сетей`
3. Вкладка `Виртуальные сети хоста`
4. Нажмите `Создать`
5. Настройте адаптер:
   - IPv4 адрес: `192.168.56.1`
   - Маска сети: `255.255.255.0`
6. Вкладка `DHCP сервер`:
   - ✅ Включить сервер (если нужен DHCP)
   - Адрес сервера: `192.168.56.100`
   - Нижняя граница: `192.168.56.101`
   - Верхняя граница: `192.168.56.254`

**1.2. Настройка VM для использования Host-Only:**

**В настройках VM:**
1. Выберите вашу VM → `Настройки`
2. `Сеть`
3. `Адаптер 1`:
   - ✅ Включить сетевой адаптер
   - Тип подключения: `Виртуальный адаптер хоста`
   - Имя: `vboxnet0` (или созданный адаптер)
4. `Адаптер 2` (если нужен интернет):
   - ✅ Включить сетевой адаптер
   - Тип подключения: `NAT`

**1.3. Настройка сети в CentOS 8:**

```bash
# Запустите VM и войдите в систему

# Узнайте имя сетевого интерфейса
ip a
# Ищите интерфейс типа enp0s3, enp0s8 и т.д.

# Настройте статический IP (замените enp0s8 на ваш интерфейс)
sudo nmcli con mod enp0s8 ipv4.addresses 192.168.56.101/24
sudo nmcli con mod enp0s8 ipv4.gateway 192.168.56.1
sudo nmcli con mod enp0s8 ipv4.dns "8.8.8.8 8.8.4.4"
sudo nmcli con mod enp0s8 ipv4.method manual
sudo nmcli con mod enp0s8 connection.autoconnect yes

# Перезапустите соединение
sudo nmcli con down enp0s8
sudo nmcli con up enp0s8

# Проверьте IP
ip a show enp0s8
```

**1.4. Проверка связности:**

**С CentOS проверьте доступность хоста:**
```bash
ping -c 4 192.168.56.1
```

**С Debian проверьте доступность VM:**
```bash
ping -c 4 192.168.56.101
```

### Вариант 2: Bridged Network (Мостовое соединение)

VM получает IP в той же сети, что и хост.

**2.1. Настройка VM:**
1. Настройки VM → Сеть
2. Адаптер 1:
   - Тип подключения: `Сетевой мост`
   - Имя: выберите физический адаптер хоста (eth0, wlan0)

**2.2. В CentOS 8:**
```bash
# VM получит IP автоматически через DHCP
# Или настройте статический IP в той же подсети, что и хост

# Узнайте текущий IP
ip a

# Если нужен статический IP (пример для сети 192.168.1.0/24):
sudo nmcli con mod enp0s3 ipv4.addresses 192.168.1.150/24
sudo nmcli con mod enp0s3 ipv4.gateway 192.168.1.1
sudo nmcli con mod enp0s3 ipv4.dns "192.168.1.1"
sudo nmcli con mod enp0s3 ipv4.method manual
sudo nmcli con up enp0s3
```

### Вариант 3: NAT + Port Forwarding

VM за NAT, доступ через проброс портов.

**3.1. Настройка проброса порта:**

В VirtualBox:
1. Настройки VM → Сеть
2. Адаптер 1: NAT
3. Дополнительно → Проброс портов
4. Добавьте правило:
   - Имя: `MySQL`
   - Протокол: `TCP`
   - IP хоста: `127.0.0.1`
   - Порт хоста: `3306`
   - IP гостя: оставьте пустым
   - Порт гостя: `3306`

**3.2. Подключение с хоста:**
```bash
mysql -h 127.0.0.1 -P 3306 -u zabbix_user -p
```

---

## 🔌 Подключение из CentOS к MySQL на хосте

### Установка MySQL клиента в CentOS 8

```bash
# Установка только клиента MySQL
sudo dnf install mysql -y

# Проверка установки
mysql --version
```

### Проверка подключения

```bash
# Подключение к MySQL на хосте
# Замените 192.168.56.1 на IP вашего хоста
mysql -h 192.168.56.1 -u zabbix_user -p zabbix

# Введите пароль пользователя

# Если подключение успешно, вы увидите:
# Welcome to the MySQL monitor...
# mysql>
```

### Тестирование базы данных

```sql
-- Проверка текущей базы
SELECT DATABASE();

-- Создание тестовой таблицы
CREATE TABLE test_table (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Вставка данных
INSERT INTO test_table (name) VALUES ('Test 1'), ('Test 2');

-- Проверка данных
SELECT * FROM test_table;

-- Удаление тестовой таблицы
DROP TABLE test_table;

-- Выход
EXIT;
```

### Настройка приложения для подключения к MySQL

**Для PHP приложений:**
```php
<?php
$host = '192.168.56.1';      // IP хоста Debian
$database = 'zabbix';
$user = 'zabbix_user';
$password = 'Strong_Password_123!';

$conn = new mysqli($host, $user, $password, $database);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}
echo "Connected successfully!";
?>
```

**Для Python приложений:**
```python
import pymysql

connection = pymysql.connect(
    host='192.168.56.1',
    user='zabbix_user',
    password='Strong_Password_123!',
    database='zabbix'
)

cursor = connection.cursor()
cursor.execute("SELECT VERSION()")
version = cursor.fetchone()
print(f"MySQL version: {version[0]}")
connection.close()
```

**Для Perl/DBI:**
```perl
use DBI;

my $dbh = DBI->connect(
    "DBI:mysql:database=zabbix;host=192.168.56.1;port=3306",
    "zabbix_user",
    "Strong_Password_123!",
    { RaiseError => 1, AutoCommit => 1 }
) or die $DBI::errstr;

print "Connected to MySQL!\n";
$dbh->disconnect();
```

**Для Zabbix:**

Редактируйте `/etc/zabbix/zabbix_server.conf`:
```ini
DBHost=192.168.56.1
DBName=zabbix
DBUser=zabbix_user
DBPassword=Strong_Password_123!
DBPort=3306
```

Перезапустите Zabbix:
```bash
sudo systemctl restart zabbix-server
sudo systemctl status zabbix-server
```

---

## 💾 Резервное копирование MySQL на хосте

### Создание скрипта автоматического бэкапа

```bash
# Создаем директорию для бэкапов
sudo mkdir -p /backup/mysql
sudo chmod 755 /backup/mysql

# Создаем скрипт
sudo nano /usr/local/bin/mysql_backup.sh
```

**Содержимое скрипта:**
```bash
#!/bin/bash

# Конфигурация
BACKUP_DIR="/backup/mysql"
MYSQL_USER="root"
MYSQL_PASS="your_root_password"
DATABASE="zabbix"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/${DATABASE}_backup_$DATE.sql"
RETENTION_DAYS=7

# Создание бэкапа
echo "Starting backup of $DATABASE at $(date)"
mysqldump -u $MYSQL_USER -p$MYSQL_PASS \
    --single-transaction \
    --quick \
    --lock-tables=false \
    $DATABASE > $BACKUP_FILE

# Проверка успешности
if [ $? -eq 0 ]; then
    echo "Backup successful: $BACKUP_FILE"
    
    # Сжатие
    gzip $BACKUP_FILE
    echo "Compressed to: ${BACKUP_FILE}.gz"
    
    # Удаление старых бэкапов
    find $BACKUP_DIR -name "${DATABASE}_backup_*.sql.gz" -mtime +$RETENTION_DAYS -delete
    echo "Old backups (>$RETENTION_DAYS days) deleted"
else
    echo "Backup FAILED!" >&2
    exit 1
fi

echo "Backup completed at $(date)"
```

```bash
# Делаем скрипт исполняемым
sudo chmod +x /usr/local/bin/mysql_backup.sh

# Тестируем скрипт
sudo /usr/local/bin/mysql_backup.sh
```

### Настройка автоматического запуска через cron

```bash
# Редактируем crontab
sudo crontab -e

# Добавляем строку для ежедневного бэкапа в 2:00 ночи
0 2 * * * /usr/local/bin/mysql_backup.sh >> /var/log/mysql_backup.log 2>&1

# Сохраняем и выходим
```

**Проверка cron задачи:**
```bash
# Просмотр установленных задач
sudo crontab -l

# Просмотр логов бэкапа
sudo tail -f /var/log/mysql_backup.log
```

---

## 🔍 Устранение проблем

### MySQL не запускается

```bash
# Проверьте логи
sudo tail -50 /var/log/mysql/error.log

# Проверьте статус
sudo systemctl status mariadb

# Проверьте конфигурацию на ошибки
sudo mysqld --verbose --help --log-bin-index=/tmp/tmp.index 2>&1 | grep -i error
```

### Не могу подключиться из VM

```bash
# На Debian проверьте, что MySQL слушает нужный интерфейс
sudo netstat -tlnp | grep 3306

# Проверьте файрвол
sudo ufw status
sudo iptables -L -n | grep 3306

# Проверьте пользователя MySQL
sudo mysql -u root -p
SELECT User, Host FROM mysql.user WHERE User='zabbix_user';

# Проверьте сеть
ping 192.168.56.1   # с CentOS
ping 192.168.56.101 # с Debian
```

### Ошибка "Access denied"

```sql
-- Пересоздайте пользователя
DROP USER 'zabbix_user'@'192.168.56.%';
CREATE USER 'zabbix_user'@'192.168.56.%' IDENTIFIED BY 'NewPassword123!';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix_user'@'192.168.56.%';
FLUSH PRIVILEGES;
```

---

## 📊 Сравнение производительности

| Метрика | MySQL на хосте | MySQL в VM | Разница |
|---------|---------------|------------|---------|
| Скорость I/O | 100% | 70-80% | **+20-30%** |
| Производительность CPU | 100% | 85-90% | **+10-15%** |
| Задержка сети | 1-2ms | 0ms | +1-2ms |
| **Общая производительность** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | **+15-25%** |

---

## 📝 Рекомендации

1. **Регулярно тестируйте бэкапы** - проверяйте восстановление
2. **Храните несколько копий** - используйте ротацию на 7 дней
3. **Мониторьте логи** - настройте алерты при сбоях
4. **Сжимайте бэкапы** - используйте gzip для экономии места
5. **Защищайте пароли** - используйте файлы конфигурации вместо командной строки
6. **Документируйте настройки** - ведите записи изменений

---

## 📄 Лицензия

MIT License - свободное использование и модификация

## 🤝 Участие в проекте

Pull requests приветствуются! Пожалуйста, тестируйте изменения перед отправкой.

---

## 📞 Поддержка

По вопросам и проблемам создавайте issue на GitHub.
