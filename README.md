# Домашнее задание к занятию «Система мониторинга Zabbix»
# Желонкин Дмитрий

### Задание 1 

Установите Zabbix Server с веб-интерфейсом.

#### Процесс выполнения
1. Выполняя ДЗ, сверяйтесь с процессом отражённым в записи лекции.
2. Установите PostgreSQL. Для установки достаточна та версия, что есть в системном репозитороии Debian 11.
3. Пользуясь конфигуратором команд с официального сайта, составьте набор команд для установки последней версии Zabbix с поддержкой PostgreSQL и Apache.
4. Выполните все необходимые команды для установки Zabbix Server и Zabbix Web Server.

#### Требования к результатам 
1. Прикрепите в файл README.md скриншот авторизации в админке.
2. Приложите в файл README.md текст использованных команд в GitHub.
Выполненные команды:
```sh
    1.  sudo apt install postgresql
    2.  wget https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.4+debian12_all.deb
    3.  dpkg -i zabbix-release_latest_7.4+debian12_all.deb
    4.  apt update
    5.  apt install zabbix-server-pgsql zabbix-frontend-php php8.2-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent
    6.  systemctl reload apache2
    7.  sudo -u postgres createuser --pwprompt zabbix
    8.  sudo -u postgres createdb -o zabbix zabbix
    9.  zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
    10.  sudo nano /etc/zabbix/zabbix_server.conf
    11.  systemctl restart zabbix-server zabbix-agent apache2
    12.  sudo systemctl restart zabbix-server zabbix-agent apache2
    13.  sudo systemctl enable zabbix-server zabbix-agent apache2
```

Административная панель Zabbix-Server:

![Админка zabbix-server](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_main_dashboard.png)
---

### Задание 2 

Установите Zabbix Agent на два хоста.

#### Процесс выполнения
1. Выполняя ДЗ, сверяйтесь с процессом отражённым в записи лекции.
2. Установите Zabbix Agent на 2 вирт.машины, одной из них может быть ваш Zabbix Server.
3. Добавьте Zabbix Server в список разрешенных серверов ваших Zabbix Agentов.
4. Добавьте Zabbix Agentов в раздел Configuration > Hosts вашего Zabbix Servera.
5. Проверьте, что в разделе Latest Data начали появляться данные с добавленных агентов.

#### Требования к результатам
1. Приложите в файл README.md скриншот раздела Configuration > Hosts, где видно, что агенты подключены к серверу
2. Приложите в файл README.md скриншот лога zabbix agent, где видно, что он работает с сервером
3. Приложите в файл README.md скриншот раздела Monitoring > Latest data для обоих хостов, где видны поступающие от агентов данные.
4. Приложите в файл README.md текст использованных команд в GitHub

Подключенные агенты:

![Подключенные агенты](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_two_greeen_hosts.png)

Лог сервера:

![Лог сервера](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_log_zabbix-agent.png)

Latest data Ubuntu:

![Latest data Ubuntu](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_latestdata_ubuntu.png)

Latest data zabbix-server:

![Latest data zabbix-server](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_latestdata_zabbixserver.png)

Команды для установки zabbix-agent для Ubuntu 24.04:
```sh
    1.  wget https://repo.zabbix.com/zabbix/7.4/release/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.4+ubuntu24.04_all.deb
    2.  dpkg -i zabbix-release_latest_7.4+ubuntu24.04_all.deb
    3.  apt update
    4.  apt install zabbix-agent
    5.  systemctl restart zabbix-agent
    6.  systemctl enable zabbix-agent
    7.  ls
    8.  cd ..
    9.  nano /etc/zabbix/zabbix_agentd.conf 
   10.  systemctl restart zabbix-agent
```

Редачим настройки zabbix-agent.conf

![Latest data zabbix-server](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_changeserv_zabbix-agent.png)
---
## Задание 3 со звёздочкой*
Установите Zabbix Agent на Windows (компьютер) и подключите его к серверу Zabbix.

Нет возможности развернуть облачную Windows. На работе сталкивался с подключением Windows Server к Zabbix. Прикладываю скриншот 


#### Требования к результатам
1. Приложите в файл README.md скриншот раздела Latest Data, где видно свободное место на диске C:

Нет возможности развернуть облачную Windows. На работе сталкивался с подключением Windows Server к Zabbix. Прикладываю скриншот 

![Windows zabbix-agent](https://github.com/deadwhitepunk/hw-smon-02/blob/main/img/image_windows_zabbix.png)
--- 

## Критерии оценки

1. Выполнено минимум 2 обязательных задания
2. Прикреплены требуемые скриншоты и тексты 
3. Задание оформлено в шаблоне с решением и опубликовано на GitHub