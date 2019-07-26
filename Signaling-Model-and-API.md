## Model
Regarding the model - currently we are sticking with **[SQLLite](https://www.sqlite.org/index.html)**, and therefore we are limited with the relational database model

To simplify the subsequent migration to the blockchain-like storage system I'm going to call every single row in the database _the block_
Currently, each block IS immutable with the exception of 3 fields: _timestamp_, ip, port

### Block Structure
`_id - INTEGER PRIMARY KEY ASC`

`uid - TEXT UNIQUE` user's id

`ip - num` stores actual user's ip

`port - num` stores actual user's port

`ttl - ?????` Игорь, прокомменть что здесь должно лежать, зачем и в каком типе.

`timestamp - timestring` stores date and time of the last communication data update, not sure we do really need this

## Api
We're sticking with REST api over classical HTTP. We should think about getting in to HTTPS hell!

### Add
Used to create new user instance in the database

Params:
* ip
* port

Answer:
* uid - generated on the server side
* timestamp

Example
`http://e.xacrett.com:9113/add?&ip=127.0.0.1&port=6458`
In this example we're assuming, that user is using external ip 127.0.0.1 and client have opened on the port 6458, that is forwarded by NAT