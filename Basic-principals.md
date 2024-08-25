[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Basic principals

The `drm-cli` is built on a variety of entities types 

## Content
- [Release entities](#release-entities)
- [Dictionaries entities](#dictionaries-entities)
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

![Basic principals diagram](https://github.com/dband-drm/drm-cli/blob/main/Images/ReleaseEntitiesRelationship.png)

## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Configure release](https://github.com/dband-drm/drm-cli/wiki/configure)
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/unstall)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
