[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Basic principals

The `drm-cli` is built on a variety of entities types 

## Content
- [Release entities](#release-entities)
- [Additional entities](#additional-entities)
- [Dictionary entities](#dictionary-entities)
- [Deployment entity](#deployment-entity)
- [Security entities](#security-entities)
- [Next steps](#next-steps)


## Release entities
`Release` is the basic container that defines how & where it is going to be deployed.

`Solution` is a pointer to a specific Source Control, where you develop & maintain your code base of your data.\
`Release` can contain one or more `Solution/s` that can point to different types of source control types (e.g. Microsoft Visual Studio, Liquibase, Flyway(Redgate), etc.).

`Project` is a pointer to a specific `Project` within a `Solution`.\
The `Project` usually contains database level objects (e.g. Tables, Functions, Stored Procedures, etc.).\
Single `Project` can be mapped to one or more `Target` database/s.\
Depends on the `Solution` `Source control` platform, the `Target` databases can differ from the other solutions `Targets`.

`Connection string` is a `Solution` related entity.\
Each `Connection string` redirects to a `Target` instance and can be used by several `Projects`.

![Basic principals diagram](https://github.com/dband-drm/drm-cli/blob/main/Images/ReleaseEntitiesRelationship.png)

## Additional entities
The `drm-cli` has also some additional entities, related to the `Release`.

`SQL script variable` represents key value variable which can be used within the `Project` SQL scripts.
The values are set at runtime.

`SQL scripts` represents SQL script that return a list of `Target` databases to deploy a `Project`.

## Dictionary entities
The `drm-cli` has several dictionary entities that the user can use & configure the `Release` with.

`Solution types` represent types of the source control solution platform (e.g. Microsoft Visual Studio, Liquibase, Flyway(Redgate), etc.).

`Connection types` represent types of the `Target` instances (e.g. Microsoft SQL Server, Oracle, PostgreSQL, MySQL, etc.).

`Target types` represent types of how to extract the list of the `Target` databases (e.g. by list or by a SQL query).

`Deployment types` represent types of deployments (e.g. Dryrun or Publish).\
**Note!!!** Dryrun generates upgrade scripts but does not run them against any `Target` database.\
Unlike Publish, which also runs the generated upgrade scripts.

`Deployment statuses` Unlike the rest of the dictionary entities, this entity is a read-only entity with used to translate the deployment statuses.


## Deployment entity
`Deployment` is a `Release` execution.\
Each Deployment represents full flow between the `Release` entities to the `Target` databases.

`Deployment try` can be configured for a `Release` that allows automatic overcome runtime failures.

`Deployment solution` represents an execution of a 'Solution` in a `Release`.

`Deployment project` represents an execution of a 'Project` in a `Solution`.

![Deployment example](https://github.com/dband-drm/drm-cli/blob/main/Images/DeploymentFlow.png)



## Security entities
This feature is not released in this version.\
In this version, all is executed, hard coded, by the superuser.

## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
