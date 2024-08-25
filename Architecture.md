[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# drm-cli architecture

In this page, we'll describe the `drm-cli` database structure & the product's folder architecture.

## Content
- [drm-cli ERDs](#drm-cli-erds)
- [drm-cli folder architecture](#drm-cli-folder-architecture)
- [Next steps](#next-steps)

## drm-cli ERDs
To get more details on drm-cli tables structure, see [drm-cli tables structure](https://github.com/dband-drm/drm-cli/wiki/tables)

### Release ERD
![Release ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Release%20ERD.PNG)

### Deployment ERD
![Deployment ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Deployment%20ERD.PNG)

## drm-cli folder architecture
<img src="https://github.com/dband-drm/drm-cli/blob/main/Images/drm-cli%20folder%20architecture.png" width="200" height="662" />

### (folder) bin
This folder is created when the drm_deploy.py or drm_crypto.py are executed and contains runtime generated files.
Among others, it contains:
* Current deployment configuration
* Generated upgrade scripts

### (Python file) drm_deploy.py
This is the main drm-cli deployment utility script.

### (JSON file) drm_deploy.config
This is the drm_deploy.py configuration file.

### (Python file) drm_crypto.py
This is the drm-cli cryptographic utility script.

### (Folder) db
This folder contains the drm-cli database.

### (Folder) deployments
This folder is created when the drm_deploy.py is executed and contains deployment history files.

### (Folder) log
This folder is created when the drm_deploy.py or drm_crypto.py are executed and contains deployment history files.

### (Folder) modules
This folder contains Python modules used by the drm-cli utilities.

## Next steps
- [drm-cli tables structure](https://github.com/dband-drm/drm-cli/wiki/tables)
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
