# Пользователи
## Создание пользователя
#### ` CREATE USER username [ [ WITH ] option [ ... ] ] `
<pre>
опции(option):    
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

## Редактирование пользователя
#### ` ALTER USER username [WITH option]; `
<pre>
опции для изменения такие же как и для создания
</pre>
> пример:  
> CREATE USER railsuser WITH NOCREATEDB PASSWORD 'NEWsimplepass';

## Удаление пользователя
#### ` DROP USER username; `
> пример:  
> DROP USER railsuser;