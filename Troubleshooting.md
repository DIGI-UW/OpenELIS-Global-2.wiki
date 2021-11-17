# Infohighway
If the connection to the infohighway appears to not be working, use the following steps to ensure that you can bring it back up again

## Check that the connection is possible from the server
The following instructions will require the user have ssh access to the server running OE
1. run `telnet xxx.xxx.xxx.xxx 443`, with the ip address of the infohighway
1. if the connection can't connect, the server cannot reach the infohighway and the network will need to be configured to allow the traffic. Contact a network administrator. If the connection succeeds, proceed to the next point.

## Check that the connection info exists, and is correct
The following instructions will use the frontend of OE and will require the user have admin privileges
1. login to OE
1. navigate to admin > External connections
1. if there is no Entry for infohighway, click `Add`. otherwise click `Edit`
1. ensure that connection type is: `Info Highway`
1. ensure that Authentication Type is: `Basic`
1. ensure the username and password are correct
1. ensure the endpoint URL is correct (`https://infohighway.govmu.org/ih-webservice/soap/query`)
1. save the values and try to search for a patient by National ID. If this fails, proceed to the next point 

## Check that extra_hosts has an entry for infohighway 
The following instructions will use files on the machine running ubuntu and will require the user be able to ssh into the server and has sudo privileges
1. ssh into the server having issues
1. check that the file `/var/lib/config/openelis-global/EXTERNAL_HOSTS` exists
1. check the contents of the file `/var/lib/openelis-global/config/EXTERNAL_HOSTS` has an entry that matches the ip address of the infohighway (`infohighway.govmu.org:xxx.xxx.xxx.xxx`)
1. rerun the latest installer by running setup_OpenELIS.py in the installer directory (usually located in `~/OpenELIS-Global_2.x.x.x_Installer/`)
1. check that the `docker-compose.yml` in the installer directory has an entry `oe.openelis.org`, and that under that property there is an `extra_hosts` property which contains the entry in `/var/lib/openelis-global/config/EXTERNAL_HOSTS`
1. if none exists, add the entry manually, making sure to keep the right indentation on the file. and run `sudo docker-compose up -d`
1. search for a patient by National ID. If this fails, contact a higher level of support


