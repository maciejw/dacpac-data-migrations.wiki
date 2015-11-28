#Migration Scenarios

Deployment of an web application sometimes is hard. We test everything and we backup our database before deploying an app, in case of something goes wrong. In this case, we rollback. We bring back previous version of an app and restore database. this can be done, when nobody put new data in out database since our last backup. What if we want to rollback our app after 3 days?

##Concepts
Introducing changes to database can be tricky, changes in nullability, column renames, separating parts of data from one table to another, changing relationships from one to many to many to many. After this kind of changes our app that we rollbacked, will most certainly crash. This kind of problem is known in programming for a long time, how to change a contract and not break clients that using it. Simple answer is you don't change a public contract once you published it. If you are certain that nobody is using it after some time you can remove obsolete parts of that contract. the same is true in case of database, but it can be done more easily, essentially when we know for a fact what apps are using our database.

This concept of making contract obsolete and giving time people to adjust is used for a long time. In .NET we have [Obsolete] attribute, in java we have @Deprecated. Sometimes like for example in MS SQL we have a list of deprecated parts of an api https://msdn.microsoft.com/en-us/library/ms143729.aspx, that will be removed in next release.

We can do the same to our database. We can change schema when our application changes, but we have to be certain that our database is compatible with previous version of an application. When we are sure that we will not rollback and nobody is using obsolete parts of schema, we can deploy our database again without deploying our application and remove obsolete parts of schema. Simple.

##Changes to schema:

###Breaking changes

### Non breaking changes




