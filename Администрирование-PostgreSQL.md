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
<br>
# Роли
## Создание Роли
#### ` CREATE ROLE rolename [ [ WITH ] option [ ... ] ]; `
<pre>
параметры(option):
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