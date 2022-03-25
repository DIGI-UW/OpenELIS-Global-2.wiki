# Backups during upgrade

During upgrade, backups are placed in the `rollback` directory of the installer directory

## Logical backup
A logical backup is an `.sql` file listing all the instructions that need to be run to recreate the DB from a fresh state. They should be used when migrating DB versions as internal file structures will likely not be the same in different DB versions.

### Restoring a logical backup created during upgrade
It is best practice to ensure that your backup works in a non-production environment db BEFORE you delete the current database. proceed with caution so data is not lost.

1. `psql -h localhost -p 5432 -U admin -d clinlims -c 'DROP DATABASE clinlims;CREATE DATABASE clinlims;ALTER DATABASE clinlims OWNER TO clinlims;'`
1. replace file name `psql -h localhost -p 5432 -U admin -d clinlims < ./rollback/<backup-name.sql>`

## Physical backups
A physical backup is a copy of all the database files in the structure that they are found on disk. It is not recommended to use them when migrating database versions as  the file structure is likely to change between versions.

### Restoring a physical backup created during upgrade
previous state is preserved in `/var/lib/openelis-global/data-old/` in case restoring does not go as planned. Move this directory back in place if you'd like to continue using it.

1. `sudo docker kill openelisglobal-database`
1. `sudo mv /var/lib/openelis-global/data/ /var/lib/openelis-global/data-old/`
1. `sudo mkdir /var/lib/openelis-global/data`
1. replace directory name `sudo cp -r ./rollback/<backup-directory-name> /var/lib/openelis-global/data/`
1. `sudo docker start openelisglobal-database`

#Continuous Backups
TODO

