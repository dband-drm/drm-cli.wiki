[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# drm-cli architecture

In this page, we'll describe the `drm-cli` database structure & the product's folder architecture.

## Content
- [drm-cli ERDs](#drm-cli-erds)
- [drm-cli folder architecture](#drm-cli-folder-architecture)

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
* pk_target_types- Primary Key (id)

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
* pk_deployment_types- Primary Key (id)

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
* pk_deployment_statuses- Primary Key (id)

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
      <td>50</td>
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
* pk_releases- Primary Key (id)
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
      <td>50</td>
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
      <td>Release id</td>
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
* pk_releases- Primary Key (id)
* uq_releases__name - Unique (name)

## drm-cli ERDs
To get more details on drm-cli tables structure, see [drm-cli tables structure](https://github.com/dband-drm/drm-cli/wiki/tables)

### Release ERD
![Release ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Release%20ERD.PNG)

### Deployment ERD
![Deployment ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Deployment%20ERD.PNG)

## drm-cli folder architecture
`Release` is the basic container that defines how & where it is going to be deployed.

## Next steps
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
