
jSQL databases are stored on the user's hard drive but are loaded into memory when jSQL is loaded. For query speed, all database operations are made in memory and are not saved to the user's hard drive until [`jSQL.persist()`](#jsqlpersist) is called.

[jSQL Docs](https://github.com/Pamblam/jSQL/wiki/jSQL-Docs)

----------


#### `jSQL.load(onLoadCallback)`

Register a callback to be fired when the database has been loaded into memory and is ready to be queried.

##### Parameters

 - **onLoadCallback**: A function to be called when the database has been loaded.

##### Example

```
jSQL.load(function(){
    jSQL.createTable('Users', ['Name', `Age`]).ifNotExists().execute();
    var allUsers = jSQL.select('*').from('Users').execute().fetchAll('ASSOC');
});
```

[Back to Top](#jsql)

----------


#### `jSQL.persist()`

Commit any changes made to the database from memory to the user's hard drive.

##### Example

```
jSQL.dropTable('Users');
jSQL.persist();
```

[Back to Top](#jsql)

----------

<p align="center"><a href="https://github.com/Pamblam/jSQL/wiki/jSQL-Docs">jSQL Docs</a></p>