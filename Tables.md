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
      <td>connection_type_id</td>
      <td>integer</td>
      <td></td>
      <td></td>
      <td></td>
      <td>Connection type id</td>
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
      <td>connection_string</td>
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
      <td>Solution path</td>
    </tr>
  </tbody>
</table>

**Indices**
* pk_sql_scripts_variables - Primary Key (id)
* uq_sql_scripts_variables - Unique (solution_id, name)

**Constraints**
* fk_sql_scripts_variables__solution_id - Foreign Key (solution_id) references solutions(id)

## Next steps
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
