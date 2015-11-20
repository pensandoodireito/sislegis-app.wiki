Depois de iniciada a máquina virtual executar os seguintes comandos:
```
cd ~/projetos/app
chmod 0777 {PATH_DO_ARQUIVO_SLACK}
git pull origin develop
jboss_stop
sudo /etc/init.d/postgres restart
sudo su - postgres
psql 
drop database sislegis;
create database sislegis;
/q
psql sislegis < {PATH_DO_ARQUIVO_SLACK}
exit
jboss_start
mvn install -P upgrade
#Enter em todos os passos
```
