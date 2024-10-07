## API Usage

```
GET /v1/db/node/ip
```

Parameters:

- `url` - The URL which information will be stored into the database (i.e wikipedia.org)

Returns:

- `ip_address` - IP Address of the node where the data is located or should be located for efficient query
- `port` - Port number of the database node
