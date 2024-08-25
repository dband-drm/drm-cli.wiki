[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Basic principals

The `drm-cli` is built on a variety of entities types 

## Content
- [Release entities](#release-entities)
- [Dictionary entities](#dictionary-entities)
- [Deployment entity](#deployment-entity)
- [Security entities](#security-entities)
- [Next steps](#next-steps)


## Release entities
`Release` is the basic container that defines how & where it is going to be deployed.

`Solution` is a pointer to a specific Source Control, where you develop & maintain your code base of your data.\
`Release` can contain one or more `Solution/s` that can point to different types of source control types (e.g. Microsoft Visual Studio, Liquibase, etc.).

`Project` is a pointer to a specific `Project` within a `Solution`.\
The `Project` usually contains database level objects (e.g. Tables, Functions, Stored Procedures, etc.).\
Single `Project` can be mapped to one or more `Target` database/s or schema/s.\
Depends on the `Solution` `Source control` platform, the `Target` databases/schemas can differ from the other solutions `Targets`.

`Connection string` is a `Solution` related entity.\
Each `Connection string` redirects to a `Target` instance and can be used by several `Projects`.

![Basic principals diagram](https://github.com/dband-drm/drm-cli/blob/main/Images/ReleaseEntitiesRelationship.png)

## Dictionary entities
The `drm-cli` has several dictionary entities that the user can use & configure the `Release` with.

`Solution type` represents that type of the source control solution platform (e.g. Microsoft Visual Studio, Liquibase, etc.).

`Solution type` represents that type of the source control solution platform (e.g. Microsoft Visual Studio, Liquibase, etc.).

`Connection type` represents the type of the `Target` instance (e.g. Microsoft SQL Server, Oracle, PostgreSQL, MySQL, etc.).

## Deployment entity
`Deployment` is a `Release` execution.\
Each Deployment represents full flow between the `Release` entities to the `Target` databases/schemas.


## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
