# domains
should be in json

# Variables

Should be defined in json
```
{ "id: "global_GMT",
  "longitude": {
   "start": -180.0, 
   "end": 180.0
  }, 
  "time": {
   "start": "1980", 
   "end": "1982"
  }
 }
```
or
```
{
 "url": "file://lgm/uvcdat/2015-01-26/sample_data/clt.nc", 
 "id": "clt", 
 "domain": {
  "longitude": {
   "start": -180.0, 
   "end": 180.0
  }, 
  "time": {
   "start": "1980", 
   "end": "1982"
  }
 }
}
```
or 
```
{
 "url": "file://lgm/uvcdat/2015-01-26/sample_data/clt.nc", 
 "id": "clt", 
 "domain": "global_GMT"
}
```
or 
```
{
 "url": "file://lgm/uvcdat/2015-01-26/sample_data/clt.nc", 
 "id": "clt"
}
```
url: where to get data from. URL should be enough to determine how to get it 
id: var in file
domain (optional): domain to restrict data to. can be string pointing to domain name or json of domain

 