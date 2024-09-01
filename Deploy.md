[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Deploy release

This page guides you how to deploy a release.
The `drm-cli` deployment has two types of deployment logs styles, decided when running the `install.py`:
* JSON style
* SQLite style

**Note!!!** for SQLite UI experience, you can install & use any client you wish.

## Content
- [Storing encryption key in memory](#storing-encryption-key-in-memory)
- [Deploy a release](#deploy-a-releasee)
- [View deployment logs](#view-deployment-logs)
- [Exception handling](#exception-handling)
- [Next steps](#next-steps)

## Storing encryption key in memory
In case the `drm-cli` was installed using encryption key, the `drm_deploy.py` utility can be executed only if the exact encryption key is provided.\
The Encryption key can be inline provided, but can also be stored in the user account environment variables.\
This way, only the user can executed the `drm_deploy.py` without the need to explicitly provide it inline.

To store the encryption key in a user account memory follow these steps:
<details>
<summary>Windows</summary>

* connect using the user account into the `drm-cli` host machine.
* Add **user** environment variable:
* Open the **control panel**.
* Select **System**.
* Select **Advanced system settings**.
* Press on **Environment variables...** button.
* Press on **Environment variables...** button.
* Press on **New...** button in the User variables (not the System variables).
* In the **Variable name** enter the text "DRM_SECRET".
* Press on the **OK** button to save the new environment variable.

That's it, the encryption key is stored and secured inside the user environment variables.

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
See example [Encrypt not encrypted drm-cli](https://github.com/dband-drm/drm-cli/wiki/secure#encrypt-clear-text-connection-string) in [Securing sensitive data](https://github.com/dband-drm/drm-cli/wiki/secure).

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
Example:
```sql
INSERT INTO connections (id, name, solution_id, connection_type_id, connection_string)
VALUES (1000, 'My new connection', 100, 1, 'Server=127.0.0.1;User Id=MyUser;Password=MyPassword;Encrypt=False;');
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

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
