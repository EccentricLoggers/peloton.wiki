## Remote Access to Peloton

The following will configure Peloton to accept remote access.

1. Add a new rule to `$DB_DIR/pg_hba.conf` to allow remote connection from certain hosts, ex:

   `host all all 192.168.0.0/24 trust`

   The above rule would grant access right to the hosts from `192.168.0.0/24`.

2. Modify one of the connection settings in `postgresql.conf`. 

   `listen_addresses = '*'`
   
   You can find this at Connections and Authentication section.

