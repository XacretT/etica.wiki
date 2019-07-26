## Model
Regarding the model - currently we are sticking with **[SQLLite](https://www.sqlite.org/index.html)**, and therefore we are limited with the relational database model

To simplify the subsequent migration to the blockchain-like storage system I'm going to call every single row in the database _the block_
Currently, each block IS immutable with the exception of 3 fields: _timestamp_, ip, port

### Block Structure
`* _id - INTEGER PRIMARY KEY ASC`
`* uid - TEXT UNIQUE`
`* ip - num`
`* port - num`
`* timestamp - timestring`