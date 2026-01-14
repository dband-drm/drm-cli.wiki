[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Configure release

This page guides you how to configure a release inside the `drm-cli` database.
The `drm-cli` has two types of databases styles, decided when running the `install.py`:
* JSON style
* SQLite style

Both do not require any installation of any 3rd' party software.
**Note!!!** for SQLite UI experience, you can install & use any client you wish.

See full configuration fields properties in [releases tables](https://github.com/dband-drm/drm-cli/wiki/tables#release-tables).

## Content
- [Connecting to the drm-cli database](#connecting-to-the-drm-cli-database)
- [Create a release](#create-a-release)
- [Add a solution to the release](#add-a-solution-to-the-release)
- [Add a connection string to the solution](#add-a-connection-string-to-the-solution)
- [Add a SQL script variable to the solution](#add-a-sql-script-variable-to-the-solution)
- [Add a target databases list SQL script to the solution](#add-a-target-databases-list-sql-script-to-the-solution)
- [Add a project to the solution](#add-a-project-to-the-solution)
- [Add a pre & post deployment script to the project](#add-a-pre--post-deployment-script-to-the-project)
- [Next steps](#next-steps)

## Connecting to the drm-cli database
<details>
<summary>JSON style</summary>

* Browse to the `drm-cli` installed folder.
* Browse into `db` folder.
* Using any editor you wish, open file `drm_db.json`.

</details>

<details>
<summary>SQLite style</summary>

* Browse to the `drm-cli` installed folder.
* Browse into `db` folder.
* Using any SQLite client, open file `drm_db.sqlite`.

</details>

## Create a release
See fields properties in of table [releases](https://github.com/dband-drm/drm-cli/wiki/tables#releases).

<details>
<summary>JSON style</summary>

* Seek for `releases` object within the JSON file.
* Add new release object to the `releases` array.

Example:
```json
{
   "id": 10,
   "name": "My new release"
}
```
</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `releases` table.
Example:
```sql
INSERT INTO releases (id, name)
VALUES (10, 'My new release');
```
</details>

## Add a solution to the release
See fields properties in of table [solution](https://github.com/dband-drm/drm-cli/wiki/tables#solutions).
**Note!!!** `release` supports multiple `solutions`.

<details>
<summary>Solution Types</summary>
 
Options for solution_type_id:
```
{
	"id": "1",
	"name": "Microsoft SQL Server" (drm-cli v1.0)
},
{
	"id": "2",
	"name": "Liquibase" (drm-cli v1.1)
},
{
	"id": "3",
	"name": "Flyway" (drm-cli v1.1)
}
```
</details>

<details>
<summary>JSON style</summary>

* Inside your new release, add new key `solutions` that is an array of objects.

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": []
}
```
* Inside your `solutions` array, add new solution object.
**Note!!!** in JSON style, no need to define fields `id` or `ordinal`.

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution"
      }
   ]
}
```
</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.
Example:
```sql
INSERT INTO solutions (id, name, release_id, ordinal, solution_type_id, path)
VALUES (100, 'My new solution', 10, 1, 1, '/mssql/my-solution');
```
</details>


## Add a connection string to the solution
See fields properties in of table [connection](https://github.com/dband-drm/drm-cli/wiki/tables#connections).
**Note!!!** `solution` supports multiple `connections`.

**Note!!!** If the drm-cli is encrypted, the connection string you add must be encrypted using the encryption key.\
See example [Encrypt clear text connection string](https://github.com/dband-drm/drm-cli/wiki/secure#encrypt-clear-text-connection-string) in [Securing sensitive data](https://github.com/dband-drm/drm-cli/wiki/secure).

<details>
<summary>Connection Types</summary>
 
Options for connection_type:
```
{
	"id": "1",
	"name": "Microsoft SQL Server"
},
{
	"id": "2",
	"name": "Oracle"
},
{
	"id": "3",
	"name": "PostgreSQL"
},
{
	"id": "4",
	"name": "MySql"
},
{
	"id": "5",
	"name": "Google BigQuery"
}
```
</details>

## SQL Server [drm-cli v1.0]
<details>
<summary>JSON style</summary>

* Inside your new solution, add new key `connections` that is an array of objects.\

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution",
         "connections": []
      }
   ]
}
```
* Inside your `connections` array, add new connection object.
**Note!!!** in JSON style, no need to define field `id`.

**Note!!!** In case the `drm-cli` is encrypted, use the [`drm_crypto.py`](https://github.com/dband-drm/drm-cli/wiki/Secure#encrypt-clear-text-connection-string) utility to convert your clear text connection string to encrypted.
Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 1,
		"connection_string": "Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;"
            }
         ]
      }
   ]
}
```
</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.

**Note!!!** In case the `drm-cli` is encrypted, use the [`drm_crypto.py`](https://github.com/dband-drm/drm-cli/wiki/Secure#encrypt-clear-text-connection-string) utility to convert your clear text connection string to encrypted.

Example:
```sql
INSERT INTO connections (id, name, solution_id, connection_type_id, connection_string)
VALUES (1000, 'My new connection', 100, 1, 'Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;');
```
</details>

## Oracle [drm-cli v1.1]
 
<details>
<summary>JSON style</summary>

* Inside your new solution, add new key `connections` that is an array of objects.\

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 3,
	 "path": "../flyway"
         "connections": []
      }
   ]
}
```
* Inside your `connections` array, add new connection object.
**Note!!!** in JSON style, no need to define field `id`.

**Note!!!** In case the `drm-cli` is encrypted, use the [`drm_crypto.py`](https://github.com/dband-drm/drm-cli/wiki/Secure#encrypt-clear-text-connection-string) utility to convert your clear text connection string to encrypted.
Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 3,
	 "path": "../flyway",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 2,
		"connection_string": "url=jdbc:oracle:thin:@//127.0.0.1:1521/XEPDB1;username=drm;password=drm;"
            }
         ]
      }
   ]
}
```

**Note!!!** Legal connection strings formats:
* "url=jdbc:oracle:thin:@//{server}:{port}/{service name};username={username};password={password};"
* "url=jdbc:oracle:thin:{username}@{password}//{server}:{port}/{service name};"

</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.

**Note!!!** In case the `drm-cli` is encrypted, use the [`drm_crypto.py`](https://github.com/dband-drm/drm-cli/wiki/Secure#encrypt-clear-text-connection-string) utility to convert your clear text connection string to encrypted.

Example:
```sql
INSERT INTO connections (id, name, solution_id, connection_type_id, connection_string)
VALUES (1000, 'My new connection', 100, 2, 'url=jdbc:oracle:thin:@//127.0.0.1:1521/XEPDB1;username=drm;password=drm;');
```
**Note!!!** Legal connection strings formats:
* "url=jdbc:oracle:thin:@//{server}:{port}/{service name};username={username};password={password};"
* "url=jdbc:oracle:thin:{username}@{password}//{server}:{port}/{service name};"
</details>
 
## PostgreSQL [drm-cli v1.1]
**Note!!!** This feature is relevant only starting `drm-cli` 1.1.0.
 
<details>
<summary>JSON style</summary>

* Inside your new solution, add new key `connections` that is an array of objects.

* Inside your `connections` array, add new connection object.
**Note!!!** in JSON style, no need to define field `id`.

**Note!!!** In case the `drm-cli` is encrypted, use the [`drm_crypto.py`](https://github.com/dband-drm/drm-cli/wiki/Secure#encrypt-clear-text-connection-string) utility to convert your clear text connection string to encrypted.

Example for Liquibase:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 2,
	 "path": "../liquibase",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 3,
		"connection_string": "url=jdbc:postgresql://127.0.0.1:5432/postgres;username=drm;password=drm;"
            }
         ]
      }
   ]
}
```

Example for Flyway:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 3,
	 "path": "../flyway",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 3,
		"connection_string": "url=jdbc:postgresql://127.0.0.1:5432/postgres;username=drm;password=drm;"
            }
         ]
      }
   ]
}
```
</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.

**Note!!!** In case the `drm-cli` is encrypted, use the [`drm_crypto.py`](https://github.com/dband-drm/drm-cli/wiki/Secure#encrypt-clear-text-connection-string) utility to convert your clear text connection string to encrypted.

Example:
```sql
INSERT INTO connections (id, name, solution_id, connection_type_id, connection_string)
VALUES (1000, 'My new connection', 100, 3, 'url=jdbc:postgresql://127.0.0.1:5432/postgres;username=drm;password=drm;');
```
</details>

## Add a SQL script variable to the solution
See fields properties in of table [sql_scripts_variables](https://github.com/dband-drm/drm-cli/wiki/tables#sql_scripts_variables).\
**Note!!!** `solution` supports multiple `sql_scripts_variables`.

<details>
<summary>JSON style</summary>

* Inside your new solution, add new key `sql_scripts_variables` that is an array of objects.\

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 1,
		"connection_string": "Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;"
            }
         ],
         "sql_scripts_variables": []
      }
   ]
}
```
* Inside your `connections` array, add new connection object.
**Note!!!** in JSON style, no need to define field `id`.

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 1,
		"connection_string": "Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;"
            }
         ],
         "sql_scripts_variables": 
         [
            {
		"name": "my_var",
		"value": "My Value"
            }
         ]
      }
   ]
}
```
</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.
Example:
```sql
INSERT INTO sql_scripts_variables (id, name, solution_id, value)
VALUES (10000, 'my_var', 100, 'My Value');
```
</details>

## Add a target databases list SQL script to the solution
**Note!!!** This table is used only in `SQLite style`.\
In `JSON style`, it is explicitly configured inside the `project` object.

**Note!!!** Relevant for `SQL Server solution` only!

When defining multiple targets deployments for the same project, it's often preferred to use SQL query that extracts a list of target database to deploy into, instead of an explicit list of target database.\
This is often used when the list of the target databases is too long or dynamically changes.

See fields properties in of table [sql_scripts](https://github.com/dband-drm/drm-cli/wiki/tables#sql_scripts).\
**Note!!!** `solution` supports multiple `sql_scripts`.

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.
Example:
```sql
INSERT INTO sql_scripts (id, name, solution_id, sql_text)
VALUES (100000, 'All user databases', 100, 'select name from sys.databases where name like 'DB_C%' order by name');
```
</details>


## Add a project to the solution
See fields properties in of table [project](https://github.com/dband-drm/drm-cli/wiki/tables#projects).\
**Note!!!** `solution` supports multiple `projects`.

<details>
<summary>JSON style</summary>

* Inside your new solution, add new key `projects` that is an array of objects.\

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 1,
		"connection_string": "Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;"
            }
         ],
         "sql_scripts_variables": 
         [
            {
		"name": "my_var",
		"value": "My Value"
            }
         ],
         "projects": []
      }
   ]
}
```
* Inside your `connections` array, add new connection object.
**Note!!!** in JSON style, no need to define fields `id` or ordinal.

Example:
```json
{
   "id": 10,
   "name": "My new release",
   "solutions": [
      {
         "name": "My new solution",
	 "solution_type_id": 1,
	 "path": "/mssql/my-solution",
         "connections": [
            {
		"name": "My new connection",
		"connection_type_id": 1,
		"connection_string": "Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;"
            }
         ],
         "sql_scripts_variables": 
         [
            {
		"name": "my_var",
		"value": "My Value"
            }
         ],
         "projects": 
         [
	    {
	        "name": "Project_B",
		"targets_compare_db": "DB_B1",
		"targets_type_id": 1,
		"deployment_properties": "[\"CreateNewDatabase=False\", \"ScriptDatabaseOptions=False\", \"CommentOutSetVarDeclarations=True\"]",
		"targets_list": "[\"DB_B1\", \"DB_B2\", \"DB_B3\", \"DB_B4\"]",
		"max_degree_in_parallel": 2,
		"timeout_in_min": 10,
		"sleep_time_in_sec": 2,
		"fail_on_error": false
	    },
	    {
		"name": "Project_C",
		"targets_compare_db": "DB_C1",
		"targets_type_id": 2,
		"deployment_properties": "[\"CreateNewDatabase=False\", \"ScriptDatabaseOptions=False\", \"CommentOutSetVarDeclarations=True\"]",
		"targets_sql_text": "select name from sys.databases where name like 'DB_C%' order by name",
		"max_degree_in_parallel": 5,
		"timeout_in_min": 30,
		"sleep_time_in_sec": 2,
		"fail_on_error": true
	    }
         ]
      }
   ]
}
```
</details>

<details>
<summary>SQLite style</summary>

* Insert using SQL command a new record to `solutions` table.
Example:
```sql
INSERT INTO projects (id, name, solution_id, ordinal, targets_compare_db, targets_type_id, targets_list, max_degree_in_parallel, timeout_in_min, sleep_time_in_sec, deployment_properties, fail_on_error)
VALUES (1000001, 'Project_B', 100, 1, 'DB_B1', 1, '["DB_B1", "DB_B2", "DB_B3", "DB_B4"]', 2, 10, 2, '["CreateNewDatabase=False", "ScriptDatabaseOptions=False", "CommentOutSetVarDeclarations=True"]', 0);

INSERT INTO projects (id, name, solution_id, ordinal, targets_compare_db, targets_type_id, targets_sql_script_id, max_degree_in_parallel, timeout_in_min, sleep_time_in_sec, deployment_properties, fail_on_error)
VALUES (1000002, 'Project_C', 100, 2, 'DB_C1', 2, 100000, 5, 30, 2, '["CreateNewDatabase=False", "ScriptDatabaseOptions=False", "CommentOutSetVarDeclarations=True"]', 1);
```
</details>

## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/uninstall)

## Add a pre & post deployment script to the project
**Note!!!** This feature is relevant only starting `drm-cli` 1.1.0.

The `drm-cli` supports running scripts before and after each project deployment against the component database. These scripts will always run as part of the deployment process for the project.

See fields properties in of table [pre_post_deployment_projects_scripts](https://github.com/dband-drm/drm-cli/wiki/tables#pre_post_deployment_projects_scripts).
**Note!!!** `project` supports multiple `pre_post_deployment_projects_scripts`.

<details>
<summary>Script Types</summary>
 
Options for script_type_id:
```
{
	"id": "0",
	"name": "Pre-deploy"
},
{
	"id": "1",
	"name": "Post-deploy"
},
{
	"id": "2",
	"name": "All"
}
```
</details>

<details>
<summary>JSON style</summary>

* Inside your project object, add a new key `pre_post_deployment_scripts` which is an array of objects.

Example:
```json
"pre_post_deployment_scripts": [
    {
        "path": "/path/to/pre_script.sql",
        "script_type_id": 1
    },
    {
        "path": "/path/to/post_script.sql",
        "script_type_id": 2
    }
]
```
</details>

<details>
<summary>SQLite style</summary>

* Insert new records into the `pre_post_deployment_projects_scripts` table.
Example:
```sql
INSERT INTO pre_post_deployment_projects_scripts (project_id, path, script_type_id)
VALUES (1000001, '/path/to/pre_script.sql', 1);

INSERT INTO pre_post_deployment_projects_scripts (project_id, path, script_type_id)
VALUES (1000001, '/path/to/post_script.sql', 2);
```
</details>

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
