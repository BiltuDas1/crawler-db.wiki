## Connecting with Databases

For connecting with all the database, list their ip addresses and the port and save it into `db.txt` and store it into the root of the script (where main.go file resides).  
The db.txt file contains would looks like this:

```
121.0.0.1:21
121.0.0.2:21
121.0.0.3:21
121.0.0.4:21
121.0.0.5:21
121.0.0.6:21
121.0.0.7:21
121.0.0.8:21
121.0.0.9:21
121.0.0.10:21
```

In each line there should be the IP address of the database with their respective Port number seperated with colon (:)  
`Note: While saving db.txt file, Make sure that the End of Line Sequence is set to LF not in CRLF, Especially in Windows Operating System`

## API Usage

```
GET /v1/db/node/ip
```

Parameters:

- `hash` - [xxh3](https://xxhash.com/) hash of the url which would be stored into the database, Only unsigned 64-bit integers are supported

Returns:

- `ip` - IP Address of the node where the data is located or should be located for efficient query
- `port` - Port number of the database node

### Example Request

```
GET http://localhost:10000/v1/db/node/ip?hash=10126080917706876631
```

Note: xxh3 hash of `wikipedia.org` is `10126080917706876631`

```
{
  "result": true,
  "content": {
    "ip": "121.0.0.9",
    "port": 21
  }
}
```
