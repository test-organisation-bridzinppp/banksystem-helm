# banksystem-helm

## Worker SQL Server connection

The worker connects to `host.docker.internal` through the
`banksystem-worker-externalsvc` ExternalName service. The default SQL Server
port and database are configured in `charts/banksystem/values.yaml`.

For SQL Server Authentication, create a Kubernetes Secret in the Helm release
namespace with a `ConnectionStrings__DefaultConnection` key containing the
connection string. Reference it when installing or upgrading the chart:

```yaml
banksystemworker:
  connectionStringSecret:
    name: banksystem-worker-db
    key: ConnectionStrings__DefaultConnection
```

The connection string should use the service name and SQL Server's actual TCP
port, for example:

```text
Server=banksystem-worker-externalsvc,1433;Database=BankSystem;User ID=<login>;Password=<password>;TrustServerCertificate=True;
```

Keep the Secret out of source control. SQL Server must have TCP/IP enabled,
listen on the configured port, and allow connections through the host firewall.