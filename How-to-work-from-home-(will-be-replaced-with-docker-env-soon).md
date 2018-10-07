At the moment there are two possible ways to work from home.
One includes submitting job and the other is only suited for basic frontend work:

# Docker (WIP)
- install docker and docker-compose (should be included in regular docker installation)
- copy conf/template.env to conf/.env and be sure to set the following parameters:
  - `SUBMIT_MODE = [LOCAL, SGE]`
  - `MONGODB_URI = <mongo uri, e.g. mongodb://172.18.0.2:27017/tkplay_dev>`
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

Set the MONGODB_URI environment variable before running the toolkit.

e.g.
`"mongodb://localhost:27017/tkplay_dev"`

and download from `http://geolite.maxmind.com/download/geoip/database/GeoLite2-City.mmdb.gz`

and set MAXMIND_DB environment variable

e.g.
`"/home/zin/GeoLite2-City.mmdb"`

