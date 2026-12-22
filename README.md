ansible-nextcloud
=================

Fork of [rbicker.nextcloud](https://github.com/rbicker/ansible-nextcloud) with fixes for deployment on AlmaLinux 9 and 10 (and other EL 8+ derivatives).

* install Nextcloud on EL 7, 8, 9 and 10 (focus: AlmaLinux 9/10)
* install dependencies: nginx, PHP (Remi), redis, MariaDB (upstream MariaDB repo)
* generate a self-signed ssl cert if `nextcloud_ssl_gen` is true
* follow best practices, performance tuning
* Nextcloud's updater.phar can be used to update the instance to the latest version
* database migrations (indices, bigint, mimetypes, repair) run on install and update

Requirements
------------

* AlmaLinux 9 / 10 (EL 7 and 8 are legacy and not actively tested)
* Ansible >= 2.16 with the `community.general` collection (`dnf_config_manager`) and the `community.mysql` collection (`mysql_db`, `mysql_user`)
* nginx listens with TLS 1.3 only: provide a certificate or set `nextcloud_ssl_gen: true`

Notes
-----

* nginx serves Nextcloud over HTTPS only (TLS 1.3); `nextcloud_http_port` serves a redirect to HTTPS.
* On EL 9+ with `nextcloud_manage_yum_repos` the role installs `php-pecl-redis6` (override with `nextcloud_php_redis_package`).
* `php-imap` comes from Remi; check it exists for your PHP stream.

Role Variables
--------------

```yaml
nextcloud_domain: nextcloud.mydomain.com # domain used in nginx and nextcloud version (REQUIRED)
mysql_root_pw_modify: true # set to false if you do NOT want to modify the mysql root password
mysql_root_pw: secret # root password for mysql
nextcloud_repo_url: https://download.nextcloud.com/server/releases # where to get the nextcloud archive
nextcloud_version: latest-18 # version to install, choose any from https://download.nextcloud.com/server/releases/ without the file extension (default: latest)
php_version: "8.0" # PHP version to install (default: "8.0")
mariadb_version: "10.11" # MariaDB version to install (default: "10.11")
nextcloud_ssl_cert: /etc/nginx/nextcloud.crt # ssl cert path
nextcloud_ssl_key: /etc/nginx/nextcloud.key # ssl key path
nextcloud_ssl_gen: false # set to true to let the role generate a self-signed cert (otherwise provide nextcloud_ssl_* files)
nextcloud_ssl_subject: '/C=CH/ST=Lucerne/L=Lucerne/CN={{ nextcloud_domain }}' # subject for self-signed ssl cert generation
nextcloud_web_root: /var/www/nextcloud # web root
nextcloud_data_root: '/nextcloud/data'
nextcloud_admin_user: admin # nextcloud admin username
nextcloud_admin_pw: admin # nextcloud admin password
nextcloud_mysql_db: nextcloud # name of nextcloud mysql db
nextcloud_mysql_user: nextcloud # username for nextcloud mysql db
nextcloud_mysql_pw: nextcloud  # password for nextcloud mysql db
nextcloud_hsts_options: max-age=15768000; includeSubDomains; preload; # if set, hsts will be enabled with the given options
nextcloud_upgrade: false # if set to true, nextcloud's updater.phar is run to upgrade nextcloud to the latest version
nextcloud_max_upload_size: 16G # max upload size
nextcloud_max_upload_time: 3600 # max upload time
nextcloud_upload_tmp_dir: /nextcloud/tmp # php tmp directory
nextcloud_http_port: 80 # http port
nextcloud_https_port: 443 # https port
nextcloud_php_memory_limit: 512M # memory_limit in php.ini
nextcloud_manage_yum_repos: true # configure epel, Remi and MariaDB yum repositories
nextcloud_config_options: # additional options to set in config.php
 - { option: overwrite.cli.url, value: "'https://nextcloud.example.com'" }
 - { option: mail_smtpmode, value: "'smtp'" }
 - { option: mail_smtpsecure, value: "'ssl'" }
 - { option: mail_domain, value: "'gmail'" }
 - { option: mail_smtphost, value: "'smtp.gmail.com'" }
 - { option: mail_from_address, value: "'john.smith'" }
 - { option: mail_smtpauthtype, value: "'LOGIN'" }
 - { option: mail_smtpauth, value: 1 }
 - { option: mail_smtpport, value: "'465'" }
 - { option: mail_smtpname, value: "'john.smith'" }
 - { option: mail_smtppassword, value: "'secret123'" }

```

Example Playbook
----------------

```yaml
- hosts: servers
  roles:
      - { role: rbicker.nextcloud, nextcloud_domain: nextcloud.mydomain.com }
```

License
-------

MIT
