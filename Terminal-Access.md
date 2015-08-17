	## Setup Data Directory
    initdb ./data
    cp ../postgresql.conf ./data   [Optional]

    ## Start the Peloton server
    pg_ctl -D ./data start

    ## Create a default user
  	createuser -s -r postgres

  	## Connect to the server
  	psql postgres
  	help

  	## Stop the server
  	pg_ctl -D ./data stop