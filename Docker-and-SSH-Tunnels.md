At the moment there are three possible ways to work from outside the MPI.

# Docker (currently broken)
Currently only KAlign, Clustal Omega and PSIBlast are available (but no database yet).
Here is how to run our containers:
- install docker and docker-compose (should be included in regular docker installation)
- run `docker-compose run --service-ports toolkit` from inside the root folder to launch the containers
- on the sbt shell use 'run 1234' to start the toolkit

# Working via ssh tunnel
If you have CGW access to the MPI servers, you can tunnel via ssh. 

e.g.

`ssh -fN -L 5556:olt.eb.local:22 -L 7500:olt.eb.local:7500 snam@cgw.tuebingen.mpg.de`

where 5556 is a custom binding to map 22 to a local port and 7500 is the port on which the toolkit instance runs (for the new frontend, you also have to forward the corresponding port).

If you work with IntelliJ IDEA, you can set it up to automatically upload your changes to a remote server via SFTP (`Tools -> Deployment`). This way you can edit files on your local machine but also test your changes live on the MPI servers.

# Working with local mongodb instance

Set the MONGODB_URI environment variable before running the toolkit, or you can use the application-ext.conf to set `mongodb.uri`.

e.g.
`"mongodb://localhost:27017/tkplay_dev"`

You also need to download a file from `http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz`

and set MAXMIND_DB environment variable to its path

e.g.
`"/home/zin/GeoLite2-City.mmdb"`

