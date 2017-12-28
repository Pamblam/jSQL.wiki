![jSQL Logo](http://i.imgur.com/VQlJKOc.png)

<hr>

jSQL (javascript Query Language) is a persistent client-side database and SQL engine that uses various methods to save a database to the user's hard drive for cross-browser persistence. jSQL can store nearly any type of data, from strings and numbers to functions and complex instances of custom objects. jSQL uses shims and low level APIs to support a wide range of browsers while maintaining efficiency without requiring any 3rds party libraries like jQuery.

----------


## Table of Contents

[**Persistence Management**](https://github.com/Pamblam/jSQL/wiki/Persistence-Management)
 - [`jSQL.load`](https://github.com/Pamblam/jSQL/wiki/Persistence-Management#jsqlloadonloadcallback)
 - [`jSQL.commit`](https://github.com/Pamblam/jSQL/wiki/Persistence-Management#jsqlcommit)
 - [`jSQL.rollback`](https://github.com/Pamblam/jSQL/wiki/Persistence-Management#jsqlrollback)
 - [`jSQL.tables`](https://github.com/Pamblam/jSQL/wiki/Persistence-Management#jsqltables)

[**Storage APIs**](https://github.com/Pamblam/jSQL/wiki/Storage-APIs)
 - [`jSQL.setApiPriority`](https://github.com/Pamblam/jSQL/wiki/Storage-APIs#jsqlsetapipriorityapi-)
 - [`jSQL.getApi`](https://github.com/Pamblam/jSQL/wiki/Storage-APIs#jsqlgetapi)

[**Querying the Database**](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database)
 - [`jSQL.query`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqlquerysqlquery)
 - [`jSQL.createTable`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqlcreatetableparams)
 - [`jSQL.select`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqlselectcolumns)
 - [`jSQL.insertInto`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqlinsertintotablename)
 - [`jSQL.dropTable`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqldroptabletablename)
 - [`jSQL.update`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqlupdatetablename)
 - [`jSQL.deleteFrom`](https://github.com/Pamblam/jSQL/wiki/Querying-the-Database#jsqldeletefromtablename)

[**`jSQLTable` class**](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class)
 - [`jSQLTable.name`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltablename)
 - [`jSQLTable.columns`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltablecolumns)
 - [`jSQLTable.data`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltabledata)
 - [`jSQLTable.colmap`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltablecolmap)
 - [`jSQLTable.renameColumn`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltablerenamecolumnoldname-newname)
 - [`jSQLTable.addColumn`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltableaddcolumnname-defaultval)
 - [`jSQLTable.loadData`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltableloaddatadata)
 - [`jSQLTable.insertRow`](https://github.com/Pamblam/jSQL/wiki/jSQLTable-class#jsqltableinsertrowdata)

[**`jSQLQuery` interface**](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface)
 - [`jSQLQuery.ifNotExists`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryifnotexists)
 - [`jSQLQuery.ignore`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryignore)
 - [`jSQLQuery.execute`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryexecutepreparedvals)
 - [`jSQLQuery.fetch`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryfetchmode)
 - [`jSQLQuery.fetchAll`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryfetchallmode)
 - [`jSQLQuery.values`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryvaluesdata)
 - [`jSQLQuery.set`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlquerysetdata)
 - [`jSQLQuery.where`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlquerywherecolumn)
 - [`jSQLQuery.from`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryfromtable)
 - [`jSQLQuery.limit`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlquerylimitlimit-offset)
 - [`jSQLQuery.orderBy`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryorderbycolumn)
 - [`jSQLQuery.asc`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlqueryasc)
 - [`jSQLQuery.desc`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlquerydesc)
 - [`jSQLQuery.distinct`](https://github.com/Pamblam/jSQL/wiki/jSQLquery-interface#jsqlquerydistinct)

[**`jSQLWhereClause` class**](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class)
 - [`jSQLWhereClause.where`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclausewherecolumn)
 - [`jSQLWhereClause.equals`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseequalsvalue)
 - [`jSQLWhereClause.preparedLike`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclausepreparedlike)
 - [`jSQLWhereClause.doesNotEqual`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclausedoesnotequalvalue)
 - [`jSQLWhereClause.lessThan`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauselessthanvalue)
 - [`jSQLWhereClause.contains`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclausecontainsvalue)
 - [`jSQLWhereClause.endsWith`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseendswithvalue)
 - [`jSQLWhereClause.beginsWith`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclausebeginswithvalue)
 - [`jSQLWhereClause.and`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseandcolumn)
 - [`jSQLWhereClause.or`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseorcolumn)
 - [`jSQLWhereClause.limit`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauselimitlimit-offset)
 - [`jSQLWhereClause.orderBy`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseorderbycolumn)
 - [`jSQLWhereClause.asc`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseasc)
 - [`jSQLWhereClause.desc`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclausedesc)
 - [`jSQLWhereClause.execute`](https://github.com/Pamblam/jSQL/wiki/jSQLWhereClause-class#jsqlwhereclauseexecute)

[**jSQL Helper Methods**](https://github.com/Pamblam/jSQL/wiki/Helper-Methods)
 - [`jSQL.reset`](https://github.com/Pamblam/jSQL/wiki/Helper-Methods#jsqlreset)
 - [`jSQL.minify`](https://github.com/Pamblam/jSQL/wiki/Helper-Methods#jsqlminifysql)
 - [`jSQL.export`](https://github.com/Pamblam/jSQL/wiki/Helper-Methods#jsqlexportexport_table_definitions-table_names)
 - [`jSQL.import`](https://github.com/Pamblam/jSQL/wiki/Helper-Methods#jsqlimport)

[**jSQL Syntax**](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax)
 - [SELECT Query syntax](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax#select-query-syntax)
 - [CREATE Query syntax](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax#create-query-syntax)
 - [UPDATE Query syntax](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax#update-query-syntax)
 - [INSERT Query syntax](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax#insert-query-syntax)
 - [DROP Query syntax](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax#drop-query-syntax)
 - [DELETE Query syntax](https://github.com/Pamblam/jSQL/wiki/jSQL-Syntax#delete-query-syntax)

[**Fun with DataTypes**](https://github.com/Pamblam/jSQL/wiki/Fun-with-DataTypes)
 - [Supported Types](https://github.com/Pamblam/jSQL/wiki/Fun-with-DataTypes#supported-types)
 - [Creating custom DataTypes](https://github.com/Pamblam/jSQL/wiki/Fun-with-DataTypes#creating-custom-datatypes)

[**Error Handling**](https://github.com/Pamblam/jSQL/wiki/Error-Handling)
 - [`jSQL.onError`](https://github.com/Pamblam/jSQL/wiki/Error-Handling#jsqlonerrorfunct)
 - [`jSQL_Error` Exception Class](https://github.com/Pamblam/jSQL/wiki/Error-Handling#jsql_error-exception-class)
 - [Error Codes](https://github.com/Pamblam/jSQL/wiki/Error-Handling#error-codes)

[**Examples**](https://github.com/Pamblam/jSQL/wiki/Examples)

[**License**](https://github.com/Pamblam/jSQL/wiki/License)