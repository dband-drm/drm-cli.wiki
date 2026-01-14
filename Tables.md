[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# drm-cli tables structure

This page, describes the drm-cli tables structure

## Content
- [Dictionary tables](#dictinary-tables)
- [Release tables](#release-tables)
- [Deployment tables](#deployment-tables)
- [Next steps](#next-steps)

## Dictionary tables
### connection_types
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>50</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_connection_types - Primary Key (id)

### solution_types
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>50</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_solution_types - Primary Key (id)

### target_types
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>50</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_target_types - Primary Key (id)

### deployment_types
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>50</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_deployment_types - Primary Key (id)

### deployment_statuses
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>50</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_deployment_statuses - Primary Key (id)

### pre_post_script_types
**Note!!!** This feature is relevant only starting `drm-cli` 1.1.0.
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>50</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_pre_post_script_types - Primary Key (id)

## Release tables
### releases
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>100</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
    <tr>
      <td>max_retries</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td>0</td>
      <td>Max number of retries</td>
    </tr>
    <tr>
      <td>is_active</td>
      <td>boolean</td>
      <td></td>
      <td></td>
      <td>true</td>
      <td>Is active?</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_releases - Primary Key (id)
* uq_releases__name - Unique (name)

### solutions
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>100</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
    <tr>
      <td>release_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Release id</td>
    </tr>
    <tr>
      <td>ordinal</td>
      <td>integer</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Ordinal</td>
    </tr>
    <tr>
      <td>solution_type_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Solution type id</td>
    </tr>
    <tr>
      <td>path</td>
      <td>string</td>
      <td>500</td>
      <td></td>
      <td></td>
      <td>Solution path</td>
    </tr>
    <tr>
      <td>is_active</td>
      <td>boolean</td>
      <td></td>
      <td></td>
      <td>true</td>
      <td>Is active?</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_solutions - Primary Key (id)
* uq_solutions__name - Unique (release_id, name)
* uq_solutions__ordinal - Unique (release_id, ordinal)

**Constraints**
* fk_solutions__release_id - Foreign Key (release_id) references releases(id)
* fk_solutions__solution_type_id - Foreign Key (solution_type_id) references solution_types(id)

### connections
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>100</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
    <tr>
      <td>solution_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Solution id</td>
    </tr>
    <tr>
      <td>connection_type_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Connection type id</td>
    </tr>
    <tr>
      <td>connection_string</td>
      <td>string</td>
      <td>500</td>
      <td></td>
      <td></td>
      <td>Connection string</td>
    </tr>
    <tr>
      <td>is_active</td>
      <td>boolean</td>
      <td></td>
      <td></td>
      <td>true</td>
      <td>Is active?</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_connections - Primary Key (id)
* uq_connections__name - Unique (solution_id, name)

**Constraints**
* fk_connections__solution_id - Foreign Key (solution_id) references solutions(id)
* fk_connections__connection_type_id - Foreign Key (connection_type_id) references connection_types(id)

### sql_scripts_variables
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>100</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
    <tr>
      <td>solution_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Solution id</td>
    </tr>
    <tr>
      <td>value</td>
      <td>string</td>
      <td>500</td>
      <td></td>
      <td></td>
      <td>Variable value</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_sql_scripts_variables - Primary Key (id)
* uq_sql_scripts_variables - Unique (solution_id, name)

**Constraints**
* fk_sql_scripts_variables__solution_id - Foreign Key (solution_id) references solutions(id)


### sql_scripts
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>100</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
    <tr>
      <td>solution_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Solution id</td>
    </tr>
    <tr>
      <td>sql_text</td>
      <td>string</td>
      <td>2000</td>
      <td></td>
      <td></td>
      <td>Variable value</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_sql_scripts - Primary Key (id)
* uq_sql_scripts__name - Unique (solution_id, name)

**Constraints**
* fk_sql_scripts__solution_id - Foreign Key (solution_id) references solutions(id)



### projects
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>100</td>
      <td></td>
      <td></td>
      <td>Name</td>
    </tr>
    <tr>
      <td>solution_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Solution id</td>
    </tr>
    <tr>
      <td>ordinal</td>
      <td>integer</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Ordinal</td>
    </tr>
    <tr>
      <td>targets_compare_db</td>
      <td>string</td>
      <td>255</td>
      <td></td>
      <td></td>
      <td>Name of target database to compare the project with</td>
    </tr>
    <tr>
      <td>targets_type_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Targets type ID</td>
    </tr>
    <tr>
      <td>targets_list</td>
      <td>string</td>
      <td>2000</td>
      <td>✅</td>
      <td></td>
      <td>JSON array, contains list of target databases</td>
    </tr>
    <tr>
      <td>targets_sql_script_id</td>
      <td>ineteger</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>SQL script id for getting targets list</td>
    </tr>
    <tr>
      <td>targets_priority</td>
      <td>text</td>
      <td>2000</td>
      <td>✅</td>
      <td></td>
      <td>JSON of a list of databases to deploy first</td>
    </tr>
    <tr>
      <td>targets_exclude</td>
      <td>text</td>
      <td>2000</td>
      <td>✅</td>
      <td></td>
      <td>JSON array, contains list of target databases to exclude from deployment</td>
    </tr>
    <tr>
      <td>max_degree_in_parallel</td>
      <td>ineteger</td>
      <td></td>
      <td></td>
      <td>1</td>
      <td>Max degree of target databases deployments in parallel</td>
    </tr>
    <tr>
      <td>timeout_in_min</td>
      <td>ineteger</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Maximum time in minutes to wait for all target database to finish deployment</td>
    </tr>
    <tr>
      <td>sleep_time_in_sec</td>
      <td>ineteger</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Sleep time in second between deployment check status</td>
    </tr>
    <tr>
      <td>deployment_properties</td>
      <td>text</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Deployment properties</td>
    </tr>
    <tr>
      <td>fail_on_error</td>
      <td>boolean</td>
      <td></td>
      <td></td>
      <td>true</td>
      <td>Fail on error?</td>
    </tr>
    <tr>
      <td>is_active</td>
      <td>boolean</td>
      <td></td>
      <td></td>
      <td>true</td>
      <td>Is active?</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_projects - Primary Key (id)
* uq_projects__ordinal - Unique (solution_id, ordinal)

**Constraints**
* fk_projects__solution_id - Foreign Key (solution_id) references solutions(id)
* fk_projects__targets_type_id - Foreign Key (targets_type_id) references target_types(id)
* fk_projects__targets_sql_script_id - Foreign Key (targets_sql_script_id) references sql_scripts(id)


### pre_post_deployment_projects_scripts
**Note!!!** This feature is relevant only starting `drm-cli` 1.1.0.
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>project_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Project id</td>
    </tr>
    <tr>
      <td>path</td>
      <td>string</td>
      <td>255</td>
      <td></td>
      <td></td>
      <td>Script path</td>
    </tr>
    <tr>
      <td>script_type_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Script type id</td>
    </tr>
     <tr>
      <td>is_active</td>
      <td>boolean</td>
      <td></td>
      <td></td>
      <td>true</td>
      <td>Is active?</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_pre_post_deployment_projects_scripts - Primary Key (id)

**Constraints**
* fk_pre_post_deployment_projects_scripts__project_id - Foreign Key (project_id) references projects(id)
* fk_pre_post_deployment_projects_scripts__script_type_id - Foreign Key (script_type_id) references pre_post_script_types(id)


## Deployment tables
### deployments
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>release_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Release id</td>
    </tr>
    <tr>
      <td>connection_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Connection id</td>
    </tr>
    <tr>
      <td>user_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td>1</td>
      <td>User id</td>
    </tr>
    <tr>
      <td>deployment_type_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Deployment type id</td>
    </tr>
    <tr>
      <td>start_time</td>
      <td>datetime</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>end_time</td>
      <td>datetime</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>error_message</td>
      <td>string</td>
      <td>200</td>
      <td>✅</td>
      <td></td>
      <td>Error description</td>
    </tr>
    <tr>
      <td>deployment_status_id</td>
      <td>integer</td>
      <td>200</td>
      <td></td>
      <td>0</td>
      <td>Deployment status id</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_deployments - Primary Key (id)

**Constraints**
* fk_deployments__release_id - Foreign Key (release_id) references releases(id)
* fk_deployments__deployment_type_id - Foreign Key (deployment_type_id) references deployment_types(id)
* fk_deployments__deployment_status_id - Foreign Key (deployment_status_id) references deployment_statuses(id)

### deployments_tries
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>deployment_id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Deployment id</td>
    </tr>
    <tr>
      <td>try_num</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Try number</td>
    </tr>
    <tr>
      <td>start_time</td>
      <td>datetime</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>end_time</td>
      <td>datetime</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>error_message</td>
      <td>string</td>
      <td>200</td>
      <td>✅</td>
      <td></td>
      <td>Error description</td>
    </tr>
    <tr>
      <td>deployment_status_id</td>
      <td>integer</td>
      <td>200</td>
      <td></td>
      <td>0</td>
      <td>Deployment status id</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_deployments_tries - Primary Key (id)

**Constraints**
* fk_deployments_tries__deployment_id - Foreign Key (deployment_id) references deployments(id)
* fk_deployments_tries__deployment_status_id - Foreign Key (deployment_status_id) references deployment_statuses(id)

### deployments_solutions
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>deployment_try_id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Deployment try id</td>
    </tr>
    <tr>
      <td>solution_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Solution id</td>
    </tr>
    <tr>
      <td>start_time</td>
      <td>datetime</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>end_time</td>
      <td>datetime</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>error_message</td>
      <td>string</td>
      <td>200</td>
      <td>✅</td>
      <td></td>
      <td>Error description</td>
    </tr>
    <tr>
      <td>deployment_status_id</td>
      <td>integer</td>
      <td>200</td>
      <td></td>
      <td>0</td>
      <td>Deployment status id</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_deployments_solutions - Primary Key (id)

**Constraints**
* fk_deployments_solutions__deployment_try_id - Foreign Key (deployment_try_id) references deployments_tries(id)
* fk_deployments_solutions__solution_id - Foreign Key (solution_id) references solutions(id)
* fk_deployments_solutions__deployment_status_id - Foreign Key (deployment_status_id) references deployment_statuses(id)

### deployments_projects
<table>
  <thead>
    <tr>
      <th>Column name</th>
      <th>Data type</th>
      <th>Length</th>
      <th>Nullable?</th>
      <th>Default value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Identification number</td>
    </tr>
    <tr>
      <td>deployment_solution_id</td>
      <td>guid</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Deployment solution id</td>
    </tr>
    <tr>
      <td>project_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Project id</td>
    </tr>
    <tr>
      <td>target_database_name</td>
      <td>string</td>
      <td>255</td>
      <td></td>
      <td></td>
      <td>Target database name</td>
    </tr>
    <tr>
      <td>start_time</td>
      <td>datetime</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>end_time</td>
      <td>datetime</td>
      <td></td>
      <td>✅</td>
      <td></td>
      <td>Start time</td>
    </tr>
    <tr>
      <td>error_message</td>
      <td>string</td>
      <td>200</td>
      <td>✅</td>
      <td></td>
      <td>Error description</td>
    </tr>
    <tr>
      <td>deployment_status_id</td>
      <td>integer</td>
      <td>200</td>
      <td></td>
      <td>0</td>
      <td>Deployment status id</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_deployments_projects - Primary Key (id)

**Constraints**
* fk_deployments_projects__deployment_solution_id - Foreign Key (solution_id) references deployment_solutions(id)
* fk_deployments_projects__project_id - Foreign Key (project_id) references projects(id)
* fk_deployments_projects__deployment_status_id - Foreign Key (deployment_status_id) references deployment_statuses(id)


## Next steps
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
