[Home](https://github.com/dband-drm/drm-cli/wiki/home)

- [drm-cli v1.0](https://github.com/dband-drm/drm-cli/wiki/drm%E2%80%90cli-v1.0) (_release date: Sep 2024_)
- [drm-cli v1.1](https://github.com/dband-drm/drm-cli/wiki/drm%E2%80%90cli-v1.1.0) (_release date: Feb 2026_)
- [drm-cli v1.2](https://github.com/dband-drm/drm-cli/wiki/drm%E2%80%90cli-v1.2.0) (_release date: Apr 2026_)

# drm-cli features table

## Version controls
<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>drm-cli v1.0</th>
      <th>drm-cli v1.1</th>
      <th>drm-cli v1.2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Visual Studio (Microsoft SQL Server projects)</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>Liquibase</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>Redgate Flyway</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
  </tbody>
</table>


## Data storage platforms
<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>drm-cli v1.0</th>
      <th>drm-cli v1.1</th>
      <th>drm-cli v1.2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Microsoft SQL Server</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>Oracle</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>PostgreSQL</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>MySQL</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td>Google BigQuery</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
  </tbody>
</table>

## Logs & tracing
<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>drm-cli v1.0</th>
      <th>drm-cli v1.1</th>
      <th>drm-cli v1.2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Basic tracing</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>Enable specific trace flags</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
  </tbody>
</table>

## drm-cli features list
<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Feature</th>
      <th>drm-cli v1.0</th>
      <th>drm-cli v1.1</th>
      <th>drm-cli v1.2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Authentication & Security</strong></td>
      <td>User authentication</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td><strong></strong></td>
      <td>User access management</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td></td>
      <td>Sensitive data encryption</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Secured deployment</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td><strong>Performance</strong></td>
      <td>Multi-Threading parallelism</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Parallelism suggestion, based on existing resources</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td><strong>Deployment</strong></td>
      <td>Multiple solutions in a single release</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Different solution types in a single release</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Configured constant runtime variables</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Configured dynamic runtime variables</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td></td>
      <td>drm-cli external one-time scripts</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td></td>
      <td>drm-cli external repeatable scripts</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Pre & post deployment scripts (Always run)</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Deploy single project to a list of multiple targets (Specified list)</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Deploy single project to a list of multiple targets (Driven from a SQL query</td>
      <td>✔️</td>
      <td>✔️(1)</td>
      <td>✔️(T.B.D)</td>
    </tr>
    <tr>
      <td></td>
      <td>Exclude targets from deployment</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Prioritize target deployment</td>
      <td>❌</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Parallel deployment</td>
      <td>✔️</td>
      <td>✔️(1)</td>
      <td>✔️(T.B.D)</td>
    </tr>
    <tr>
      <td></td>
      <td>Scheduled deployments</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    <tr>
      <td></td>
      <td>Intelligent Upgrade (comparison-based)</td>
      <td>✔️</td>
      <td>✔️(2)</td>
      <td>✔️(T.B.D)</td>
    </tr>
    <tr>
      <td><strong>Deployment exception handling</strong></td>
      <td>Exception logging</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Automated retries</td>
      <td>✔️</td>
      <td>✔️</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td></td>
      <td>Release failure recovery</td>
      <td>✔️</td>
      <td>✔️(1)</td>
      <td>✔️(T.B.D)</td>
    </tr>
    <tr>
      <td><strong>Targets alignment mode</strong></td>
      <td>Align each of the listed targets</td>
      <td>✔️</td>
      <td>✔️(1)</td>
      <td>✔️(T.B.D)</td>
    </tr>
    <tr>
      <td></td>
      <td>Parallel targets alignment</td>
      <td>✔️</td>
      <td>✔️(1)</td>
      <td>✔️(T.B.D)</td>
    </tr>
    <tr>
      <td><strong>Notifications & Alerts</strong></td>
      <td>Notification configuration</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    <tr>
      <td></td>
      <td>Exception notifications</td>
      <td>❌</td>
      <td>❌</td>
      <td>T.B.D</td>
    </tr>
    </tr>
  </tbody>
</table>



## AI Integration *[#drm-cli v1.2]*
<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>drm-cli v1.0</th>
      <th>drm-cli v1.1</th>
      <th>drm-cli v1.2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>MCP Server (8 DRM tools for Claude)</td>
      <td>❌</td>
      <td>❌</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>AI Agent (natural language → DRM operations)</td>
      <td>❌</td>
      <td>❌</td>
      <td>✔️</td>
    </tr>
    <tr>
      <td>Claude Code skills (/drm-deploy, /drm-status, /drm-plan, /drm-release)</td>
      <td>❌</td>
      <td>❌</td>
      <td>✔️</td>
    </tr>
  </tbody>
</table>

## Distribution *[#drm-cli v1.2]*
<table>
  <thead>
    <tr>
      <th>Feature</th>
      <th>drm-cli v1.0</th>
      <th>drm-cli v1.1</th>
      <th>drm-cli v1.2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>npm package (npmjs.com)</td>
      <td>❌</td>
      <td>❌</td>
      <td>✔️</td>
    </tr>
  </tbody>
</table>

#### **Legend**:
- ✔️: Supported
- ✔️(): Partially supported, see [Notes](#notes)
- ❌: Not Supported
- T.B.D: To be decided

#### **Notes**:
(1): Supported only in Microsoft SQL Server source control\
(2): Supported only in Microsoft SQL Server data storage platform\
(T.B.D): To be decided

[Home](https://github.com/dband-drm/drm-cli/wiki/home)