[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# drm-cli architecture

In this page, we'll describe the `drm-cli` database structure & the product's folder architecture.

## Content
- [drm-cli tables structure](#drm-cli-tables-structure)
- [drm-cli ERDs](#drm-cli-erds)
- [drm-cli folder architecture](#drm-cli-folder-architecture)

## drm-cli-tables-structure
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

## drm-cli ERDs
### Release ERD
![Release ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Release%20ERD.PNG)

### Deployment ERD
![Deployment ERD](https://github.com/dband-drm/drm-cli/blob/main/Images/Deployment%20ERD.PNG)

## drm-cli folder architecture
`Release` is the basic container that defines how & where it is going to be deployed.

## Next steps
- [Install drm-cli](https://github.com/dband-drm/drm-cli/wiki/install)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
