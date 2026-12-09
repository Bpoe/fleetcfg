# Fleet Config

**Manage desired state across your Windows and Linux machines with Microsoft DSC.**

Fleet Config is a lightweight, self-hosted configuration management service for
[Microsoft Desired State Configuration (DSC) v3](https://github.com/PowerShell/DSC).
It gives you a central place to define what your machines should look like,
deliver those configurations, and see the results of their execution.

Use Fleet Config to keep packages installed, services running, files configured,
or security settings consistent across servers, workstations and virtual machines.
You author standard DSC documents using the resources appropriate for each
machine; Fleet Config distributes them without needing SSH or WinRM access to
each host.

## Why Fleet Config?

- **Declarative:** describe the desired state in DSC YAML or JSON rather than
  writing a script that connects to every machine.
- **Pull-based:** machines initiate connections to the server and fetch their
  assigned configurations. Unchanged configurations are not downloaded again.
- **Continuous reconciliation:** machines can keep enforcing desired state locally,
  even when disconnected from the server.
- **Central visibility:** inspect the latest execution results and see whether
  machines have reported against the currently assigned configuration revision.
- **Self-hosted:** run a single server with SQLite or use PostgreSQL and shared
  report storage for multi-replica deployments.
- **Automation-friendly:** manage configurations from the CLI, a CI/CD pipeline
  or the REST API. Optional AMQP events integrate with other systems.

## How it works

```mermaid
flowchart LR
    A["Administrator or CI/CD"] -->|"fleetcfg / REST API"| B["Fleet Config server<br/>fleetcfgd"]
    C["Machine sync agent<br/>fleetsyncd"] -->|"Poll desired state"| B
    C -->|"Upload execution reports"| B
    C -->|"Publish local configuration files"| D["Local reconciler<br/>dscd"]
    D -->|"Write local results"| C
    D -->|"Execute DSC"| E["Machine resources"]
```

| Component | Where it runs | Responsibility |
| --- | --- | --- |
| `fleetcfgd` | Central server | Stores machines, desired configurations, credentials and latest execution reports; exposes the HTTP API. |
| `fleetcfg` | Administrator workstation or CI/CD runner | Manages machines and configurations, inspects status and reports, and provides a terminal UI. |
| [`fleetsyncd`](https://github.com/Bpoe/fleetsync) | Each managed machine | Registers the machine, downloads assigned configurations and uploads execution results. |
| [`dscd`](https://github.com/Bpoe/dsc-reconciler) | Each managed machine | Continuously reconciles local configuration documents using Microsoft DSC. |

This repository contains the server and administration CLI. The sync agent and
reconciler are installed separately on managed machines. The server does not
execute DSC and does not require DSC to be installed.

Each machine can have multiple named configurations, each consisting of a DSC
document and optional parameters. The same document can be applied to multiple
machines; assignments are currently explicit and per-machine, not group- or
label-based.

## Getting started

The following example starts a local Fleet Config server, enrolls a machine
named `demo01`, assigns an audit-only DSC configuration, and inspects its results.

### 1. Install Fleet Config

Download the server and CLI from [GitHub Releases](https://github.com/Bpoe/fleetcfg/releases).
Both executables are included in the release archives.

| Platform | Available packages |
| --- | --- |
| Linux (amd64 / arm64) | DEB, RPM, tar.gz |
| Windows (amd64) | MSI, ZIP |
| Containers (Linux amd64 / arm64) | `ghcr.io/bpoe/fleetcfg:<release-tag>` |

For this walkthrough, extract the archive and put its `bin` directory on
your PATH. Verify the downloads against the release's `SHA256SUMS`; builds
are not signed.

For permanent service installations, native packages, Docker Compose, or
building from source, see the [installation and operations guide](docs/operations.md).
Native packages register the server service but do not start it automatically.

### 2. Start the server

For a local evaluation, SQLite is sufficient. Run the following in a private
working directory on the server (Linux shell):

```sh
umask 077
mkdir -p data/reports
fleetcfgd bootstrap -database-dsn data/registry.db -name operator
fleetcfgd -database-dsn data/registry.db -report-root data/reports
```

Save the administrator API key printed by bootstrap securely. It is shown only
once. Keep the server running.

The server listens on `http://127.0.0.1:8080` by default. In a second terminal:

```sh
fleetcfg config set-context local --server http://127.0.0.1:8080
fleetcfg config use-context local
fleetcfg ping
fleetcfg auth login --api-key-stdin
```

Supply the administrator key on standard input and finish input (Ctrl+D on
Linux), or pipe it from a protected secret store. Then verify authentication:

```sh
fleetcfg get machines
```

This loopback HTTP example is for local evaluation. To enroll remote machines,
first configure a reachable HTTPS endpoint using [native TLS or a reverse
proxy](docs/operations.md#http-https-and-health), and update your CLI context
(after logging out) to use that endpoint.

### 3. Enroll a machine

On the administrator workstation, create a short-lived registration token:

```sh
fleetcfg create registration-token --ttl 30m
```

Transfer the token securely to the machine. Install compatible releases of
[DSC Reconciler](https://github.com/Bpoe/dsc-reconciler) and
[Fleet Config Sync](https://github.com/Bpoe/fleetsync), together with Microsoft
DSC and any required DSC resources (see the reconciler's platform-specific
installation instructions).

On the managed Linux machine:

```sh
sudo fleetsyncd register demo01 --server https://fleetcfg.example.com
# Enter the registration token when prompted.
sudo systemctl start fleetsyncd
```

Replace the example URL with your server's actual HTTPS origin. If evaluating
all components on the same machine, use the loopback URL from step 2 instead.
Ensure the local `dscd` service is running.

Registration creates the machine record and provisions its own machine-scoped
API key. No administrator key is needed on the managed machine. See the
[sync agent deployment guide](https://github.com/Bpoe/fleetsync/blob/main/docs/deployment.md)
for Windows enrollment and manual provisioning.

Back on the administrator workstation:

```sh
fleetcfg get machines
```

### 4. Assign a configuration

Save this ordinary DSC v3 document as `demo.yaml`. It uses the DSC debug Echo
resource and selects audit-only reconciliation, so the example does not enforce
changes to the machine.

```yaml
$schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
metadata:
  dscd:
    operation: test
    frequency: 5m
resources:
  - name: Example
    type: Microsoft.DSC.Debug/Echo
    properties:
      output: Hello from Fleet Config
```

Apply it to the enrolled machine:

```sh
fleetcfg apply configuration demo --machine demo01 -f demo.yaml
fleetcfg get configurations --machine demo01
```

The sync agent retrieves the configuration during its next poll and publishes
it locally. The reconciler executes DSC and the sync agent uploads the result.

For real configurations, replace the example resource with the resources that
manage the settings you care about. Use `operation: set` (the default when
omitted) to enforce desired state, `test` to audit it, or `export` to collect
observed state where supported by the configuration's resources.

### 5. Inspect results

Once the machine has synchronized and reported:

```sh
fleetcfg describe machine demo01
fleetcfg describe configuration demo --machine demo01
fleetcfg get reports --machine demo01
fleetcfg get report --machine demo01 --configuration demo --latest --content -o yaml
```

Or open the interactive terminal UI:

```sh
fleetcfg tui
```

Browse machines, assigned configurations, and their latest reports. Fleet Config
distinguishes reports for the current desired revision from stale or missing
reports. Successful execution does not necessarily mean a machine is compliant:
a successful DSC test can report drift. The service retains the latest accepted
report per configuration, not an execution history.

## Manage configurations as code

For a Git-based workflow, you can store Fleet Config manifests alongside your
infrastructure code. A manifest wraps a DSC document with its configuration
name and target machine.

Save as `fleet-config.yaml`:

```yaml
apiVersion: fleetcfg/v1
kind: Configuration
metadata:
  name: demo
spec:
  machine: demo01
  template:
    $schema: https://aka.ms/dsc/schemas/v3/bundled/config/document.json
    metadata:
      dscd:
        operation: test
        frequency: 5m
    resources:
      - name: Example
        type: Microsoft.DSC.Debug/Echo
        properties:
          output: Hello from Fleet Config
```

```sh
# Validate manifest structure without changing the server.
fleetcfg apply -f fleet-config.yaml --dry-run=client

# Create or update the desired configuration.
fleetcfg apply -f fleet-config.yaml

# Export a reusable manifest.
fleetcfg export configuration demo --machine demo01
```

Manifests support optional `spec.parameters`, multiple YAML documents, and
multiple input files. Applying an unchanged configuration is a no-op. Omitting
a configuration from a manifest does not delete it. A CI/CD job can apply
reviewed changes with an administrator API key provided by its secret store;
Fleet Config itself does not watch Git repositories.

To stop managing the example configuration:

```sh
fleetcfg delete configuration demo --machine demo01
```

Deleting an assignment stops future local reconciliation after synchronization;
it does not undo changes already made by DSC.

See the [CLI guide](docs/cli.md) for parameters, contexts, scripting, key rotation,
export, and other administration commands.

## Deployment and storage

A small installation needs only `fleetcfgd`, a local SQLite database, and a
persistent directory for reports. PostgreSQL is supported for multi-replica
server deployments; replicas must share the same report filesystem. Back up
the database and report directory together.

Fleet Config supports native HTTPS or TLS termination at a reverse proxy,
separate administrator and machine credentials, optional OpenTelemetry
instrumentation, and optional AMQP 1.0 notifications. Keep configurations,
parameters, reports and credentials protected: they may contain secrets.

See the [operations guide](docs/operations.md) for deployment, backups,
configuration, monitoring and recovery. The project is under active development;
real-NFS multi-replica acceptance remains pending, and the companion sync agent
also has outstanding target-deployment acceptance checks. No fleet-size or HA
guarantee is implied.

## Documentation

| Guide | Contents |
| --- | --- |
| [Administration CLI](docs/cli.md) | Commands, authentication, manifests, reports and terminal UI |
| [Operations](docs/operations.md) | Installation, containers, HTTPS, backups, telemetry and recovery |
| [Server reference](docs/server-reference.md) | Server settings, detailed behavior, release and development checks |
| [HTTP API](docs/api.md) | Integrate with the server directly |
| [Architecture and design](docs/design.md) | Component boundaries and consistency model |
| [Eventing](docs/eventing.md) | Optional AMQP notifications |
| [Migration from DSC Registry](docs/migration.md) | Upgrade existing deployments |

## Contributing

To build from source, use the Go version specified in [go.mod](go.mod)
(Go 1.26 or newer at present):

```sh
go build ./...
go test ./...
go vet ./...
```

See [development checks](docs/server-reference.md#development-checks) for
formatting, race tests, PostgreSQL integration tests, and release validation.
The [implementation plan](docs/implementation-plan.md) records staged work.

## License

Fleet Config is released under the [MIT License](LICENSE).
