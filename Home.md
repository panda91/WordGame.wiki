
# Prerequisites

1. Java 8
2. Play Framework - activator
3. Mongodb

You must install mongodb to restore database from 

# Installing Project

## Import mongo database

First, Open command prompt -> input following:
`mongorestore --db word_scramble --collection words --drop --dir <bson files>`

Note: **<bson files>** here is path of bson file. For example: 
`mongorestore --db word_scramble --collection words --drop --dir \db_resource\word_scramble\words.bson`

