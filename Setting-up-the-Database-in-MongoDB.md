# To get the database set up on the cloud you can sign up for a MongoDB free Cluster.

## Connecting to the Mongo Shell using the command line
`mongo "mongodb+srv://reactappcluster-w9oka.mongodb.net/test" --username shivi`

## To see the databases in the cluster 
`show dbs`

## To create a db
`use DB_Name`
This command will create a database with the name DB_Name if it doesn't already exist

## To make a collection
`db.createCollection('CollectionName')`

### To upload a file using mongo import (Remember you need to be out of the shell to use this)
`mongoimport --host <Primary-Cluster-Address> --db <DB_Name> --type json --file <FileName> --jsonArray --authenticationDatabase admin --ssl --username <UserName> --password <Password>`

<Primary-CLuster-Address can be found when you click on the cluster name, followed by primary cluster>