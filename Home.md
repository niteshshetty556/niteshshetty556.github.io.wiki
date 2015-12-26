create database login;

grant all on radiant_dev.* to root@'%' identified by 'password';

flush privileges;