# Пользователи
## Создание Пользователя
#### ` CREATE USER username [ [ WITH ] option [ ... ] ] `
<pre>
параметры(option):    
      SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | CREATEUSER | NOCREATEUSER
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED | UNENCRYPTED ] PASSWORD 'password'
    | VALID UNTIL 'timestamp' 
    | IN ROLE role_name [, ...]
    | IN GROUP role_name [, ...]
    | ROLE role_name [, ...]
    | ADMIN role_name [, ...]
    | USER role_name [, ...]
    | SYSID uid  
</pre>
> пример:  
> CREATE USER railsuser WITH SUPERUSER CREATEDB CREATEROLE PASSWORD 'simplepass';

## Редактирование Пользователя
#### ` ALTER USER username [WITH option]; `
<pre>
опции для изменения такие же как и для создания
</pre>
> пример:  
> CREATE USER railsuser WITH NOCREATEDB PASSWORD 'NEWsimplepass';

## Удаление Пользователя
#### ` DROP USER username; `
> пример:  
> DROP USER railsuser;


# Роли
## Создание Роли
#### ` CREATE ROLE имя [ [ WITH ] параметр [ ... ] ] `
<pre>
параметр:
      SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | CREATEUSER | NOCREATEUSER
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT предел_подключений
    | [ ENCRYPTED | UNENCRYPTED ] PASSWORD 'пароль'
    | VALID UNTIL 'дата_время'
    | IN ROLE имя_роли [, ...]
    | IN GROUP имя_роли [, ...]
    | ROLE имя_роли [, ...]
    | ADMIN имя_роли [, ...]
    | USER имя_роли [, ...]
    | SYSID uid
</pre>
> пример:  
> CREATE ROLE admin WITH CREATEDB CREATEROLE;

## Редактирование Роли
#### ` ALTER ROLE указание_роли [ WITH ] параметр [ ... ] `
<pre>
параметр:
      SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | CREATEUSER | NOCREATEUSER
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT предел_подключений
    | [ ENCRYPTED | UNENCRYPTED ] PASSWORD 'пароль'
    | VALID UNTIL 'дата_время'

ALTER ROLE имя RENAME TO новое_имя

ALTER ROLE { указание_роли | ALL } [ IN DATABASE имя_бд ] SET параметр_конфигурации { TO | = } { значение | DEFAULT }
ALTER ROLE { указание_роли | ALL } [ IN DATABASE имя_бд ] SET параметр_конфигурации FROM CURRENT
ALTER ROLE { указание_роли | ALL } [ IN DATABASE имя_бд ] RESET параметр_конфигурации
ALTER ROLE { указание_роли | ALL } [ IN DATABASE имя_бд ] RESET ALL

Здесь указание_роли:

  [ GROUP ] имя_роли
  | CURRENT_USER
  | SESSION_USER
</pre>
> пример:  
> ALTER ROLE admin NOCREATEROLE NOCREATEDB;

## Удаление Роли
#### ` DROP ROLE [ IF EXISTS ] имя [, ...]; `
> пример:  
> DROP ROLE IF EXISTS railsuser , railsadmin;

