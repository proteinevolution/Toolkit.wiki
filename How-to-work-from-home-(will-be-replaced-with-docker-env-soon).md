At the moment there are two possible ways to work from home.
One includes submitting job and the other is only suited for basic frontend work:

# Docker (WIP)
- install docker and docker-compose (should be included in regular docker installation)
- run `docker-compose build`
- run `docker-compose up`
- You need to provide the following environment variables:
    - MODELLER_KEY

# Working via ssh tunnel
go to Henry Vogt and get cgw access, then 

e.g.

`ssh -fN -L 5556:olt.eb.local:22 -L 7500:olt.eb.local:7500 snam@cgw.tuebingen.mpg.de`

where 5556 is a custom binding to map 22 to a local port and 7500 is the port on which the toolkit instance runs.

# Working with local mongodb instance

go to the base.conf and override the following settings:

e.g.
`mongodb.uri = "mongodb://localhost:27017/tkplay_dev"`

and download from `http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz`

and set 

e.g.
`maxmindDB = "/home/zin/GeoLite2-City.mmdb"`

