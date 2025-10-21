FROM Mysql:8.0.33 
LABEL "Project"="Vprofile"
LABEL "Author"="Immad"


ENV MySQL_ROOT_PASSWORD="vprodbpass"
ENV MySQL_DATABASE="accounts"

ADD db_backup.sql docker-entrypoint-initdb.d/db_backup