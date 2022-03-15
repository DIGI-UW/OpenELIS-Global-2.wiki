## Replacing old certs

The simplest way to replace old certs is to delete the old files `sudo rm /etc/openelis-global/keystore/etc/openelis-global/client_facing_keystore` and recreate them from the new certs as you would on original installation. Be sure to load the certs into the truststore as you would normally

If you wish to only update the front end cert for end users, you can remove and recreate only `/etc/openelis-global/client_facing_keystore`.

