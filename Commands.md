# Restoring DB

```
sudo mongorestore --host=127.0.0.1 --port=27017 --authenticationDatabase admin --username admin_username --password pass_word "label_it/label_it.bson"
```

```mongo
> show dbs 
> use dummyDB
> db.createUser({
        user: "NEW USERNAME",
        pwd: "NEW PASSWORD",
        roles:[
                {
                        "role" : "readWrite",
                        "db": "dummyDB"
                }
        ]
})
```