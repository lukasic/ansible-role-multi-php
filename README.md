Ansible Role: Multi PHP
=========

Ansible role providing multiple PHP versions on Debian.

Changelog
---------

1.12.0

* Support PHP 8.6

1.11.0

* feat: switch Ubuntu repozitories from PPA to deb.sury.org

1.10.0

* feat: add `php_apt_package_state` to override apt behaviour
* feat: add support for Ubuntu 26.04 Resolute

1.9.1

* fix: lazy resolving of dynamic modules

1.9.0

* Remove phpXY_all_modules, replace them with automatic discovery of all modules. Reasons:
  * In upstream repository modules are added/removed during the life of version.
  * Module list sometimes differs on different distro versions
* Support using different apt mirror than official.
  * Useful if you keep your own mirror with multiple minor versions, or want to specify snapshoted repo containing EOL Ubuntu/Debian version.
* Added molecule tests.

1.8.1

* Exclude opcache from php85_default_modules
  * It is not always included, see [changelog / Make OPcache non-optional](https://www.php.net/ChangeLog-8.php#8.5.0)

1.8.0

* Support PHP 8.5

1.7.0

* Support Debian 13 and newer (without apt-key)

1.6.0

* Support PHP 8.4

1.5.1

* Fix excluding JSON module for PHP 8.0+

1.5.0

* Support PHP 8.3

1.4.0

* Support PHP 8.2

1.3.1

* Remove json module for PHP 7.4+

1.3.0

* Add variable php_remove_unused_modules
  * Default -> false
  * If set to true, removes php modules not specified in `php` var
* Add variable php_remove_unused_versions
  * Default -> false
  * If set to true, removes php versions not specified in `php` var
* Fix: replace <0xa0> characters

1.2.0

* Support PHP 8.1

1.1.2

* Fix php_default_version
* Fix extensions redis and imagick

1.1.1

* Update README
* Fix Ansible Lint errors

1.1.0

* Support installation on Ubuntu, tested Focal

1.0.0

* Support installation of different PHP versions on Debian Buster

Installation
------------

Using `ansible-galaxy`:

```bash
$ ansible-galaxy install lukasic.php
```

Using `requirements.yml`:

```yaml
- src: lukasic.php
```

Requirements
------------

Role requires APT repository [deb.sury.org](https://deb.sury.org), provided by Ondrej Sury.

Role is tested and used in production deployments of Debian 10/11/12/13, and LTS versions of Ubuntu 20.04/22.04/24.04.

Other distributions based on Debian/Ubuntu should work too.

Role Variables
--------------

Default PHP version:

```yaml
php_default_version: "7.3"
```

List of PHP modules to be installed across all versions:

```yaml
php_default_modules:
 - bcmath
 - bz2
 - curl
 - gd
 - readline
 - json
 - mysql
 - soap
 - opcache
 - xml
 - xmlrpc
 - zip
```

Can be specialized by:

```yaml
php56_default_modules: "{{ php_default_modules }}"
php70_default_modules: "{{ php_default_modules }}"
php71_default_modules: "{{ php_default_modules }}"
php72_default_modules: "{{ php_default_modules }}"
php73_default_modules: "{{ php_default_modules }}"
php74_default_modules: "{{ php_default_modules }}"
php80_default_modules: "{{ php_default_modules }}"
php81_default_modules: "{{ php_default_modules }}"
```

You can define following variables for your own mirror:

```yaml
php_mirror: https://repo.example.org/sury-php-mirror/
php_mirror_key_url: https://repo.example.org/sury-php-mirror/key.gpg
php_mirror_key_dest: /usr/share/keyrings/php-repo-mirror.gpg
```

One special super variable:

```yaml
php: []
```

This variable controls installed PHP versions, modules and is used to configure PHP settings. See examples below.


Dependencies
------------

None.

Example Playbook
----------------

Example 1: Just install PHP 5.6 and 7.3

```yaml
- hosts: php
  roles:
     - lukasic.php
  vars:
    php:
      - version: php56
      - version: php73
```

Example 2: Install PHP 5.6, 7.3, 8.0 with extra modules and configures global CLI/FPM settings.

```yaml
- hosts: php
  roles:
     - lukasic.php
  vars:
    # local variable, see below
    common_fpm_ini:
     - { "section": "PHP",     "key": "max_execution_time",             "value": "360"  }
     - { "section": "PHP",     "key": "post_max_size",                  "value": "64MB" }
     - { "section": "PHP",     "key": "upload_max_filesize",            "value": "64MB" }
     - { "section": "opcache", "key": "opcache.enable",                 "value": "1"    }
     - { "section": "opcache", "key": "opcache.memory_consumption",     "value": "512"  }
     - { "section": "opcache", "key": "opcache.max_accelerated_files",  "value": "500"  }
    php:
     - version: php56
       fpm_ini: "{{ common_fpm_ini }}"
       cli_ini:
        - section: "PHP"
          key: "memory_limit"
          value: "2048M"
     - version: php73
       modules_extra: ['pgsql', 'gd']
       fpm_ini: "{{ common_fpm_ini }}"
     - version: php80
       modules_extra: ['pgsql', 'gd']
       fpm_ini: "{{ common_fpm_ini }}"
```

License
-------

WTFPL

Author Information
------------------

The role was created in 2020 by [Lukáš Kasič](https://github.com/lukasic).
