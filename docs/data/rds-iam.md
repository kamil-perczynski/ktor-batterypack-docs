# RDS IAM Authentication

`RdsHikariCredentialsProvider` lets the [database](/data/database) pool log in to Amazon RDS with IAM authentication instead of a password. Each new connection gets a short-lived token signed with the application's AWS credentials, and the database checks it against IAM.

It makes three things easy:

- **no database password to manage**: there's nothing secret in `application.yaml`, in environment variables or in a secrets store, so there's nothing to rotate or leak,
- **access through IAM**: granting and revoking database access is an IAM policy change, with the same audit trail as the rest of your AWS permissions,
- **workload identity**: on EKS or ECS, the pod's or task's IAM role is the database credential.

The provider plugs into HikariCP as a `HikariCredentialsProvider`, so the pool, the readiness check and Exposed work exactly as with a password. It only affects how connections authenticate, not how they're used.

What it deliberately doesn't do: it doesn't configure TLS (you add that to the JDBC URL), create the database user, or write the IAM policy. And it's specific to RDS and Aurora. Other managed databases use other token schemes.

AWS recommends IAM authentication for workloads that open fewer than 200 new connections per second. A pooled application opens a handful per minute, so that limit only matters for pools that churn connections.

## Dependency

The provider lives in `ktor-batterypack-database`, which declares the AWS SDK's RDS module as optional. Add it yourself:

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.database)
    implementation(batterypackLibs.aws.rds)
}
```

Without it, the provider class can't be loaded and the boot fails with a `NoClassDefFoundError` as soon as Koin creates the bean.

## Preparing the database and IAM

Two things must exist on the AWS side before the application can connect. Both are outside the application, so they're shown here only briefly; the [RDS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html) covers them in full.

First, IAM authentication must be enabled on the instance, and the database user must be allowed to use it. On PostgreSQL:

```sql
CREATE USER orders_app;
GRANT rds_iam TO orders_app;
```

A user with the `rds_iam` role can no longer log in with a password.

Second, the application's IAM role needs `rds-db:connect` for that user:

```json
{
  "Effect": "Allow",
  "Action": "rds-db:connect",
  "Resource": "arn:aws:rds-db:eu-central-1:123456789012:dbuser:db-ABCDEFGHIJKLMNOP/orders_app"
}
```

The resource names the instance by its resource ID (`db-...`), not by its name, and the database user at the end.

## Wiring

The battery looks for a `HikariCredentialsProvider` bean when it builds the pool. Publish one, and the pool uses it instead of `database.password`:

```kotlin
import com.zaxxer.hikari.HikariCredentialsProvider
import io.github.ktor_batterypack.database.DatabaseProps
import io.github.ktor_batterypack.database.RdsHikariCredentialsProvider
import org.koin.core.annotation.Singleton
import software.amazon.awssdk.auth.credentials.DefaultCredentialsProvider
import software.amazon.awssdk.regions.Region

@Singleton(binds = [HikariCredentialsProvider::class])
fun rdsCredentials(props: DatabaseProps): RdsHikariCredentialsProvider {
    val (host, port) = RdsHikariCredentialsProvider.extractHostAndPort(props.url)  // (1)
    return RdsHikariCredentialsProvider(
        hostname = host,
        port = port,
        username = props.user,
        region = Region.EU_CENTRAL_1,                                                 // (2)
        credentialsProvider = DefaultCredentialsProvider.builder().build()            // (3)
    )
}
```

1. The token is bound to a host and port, so they must match the ones the pool connects to. Taking both from `database.url` keeps them in sync. Write the port into the URL explicitly: `extractHostAndPort` returns `-1` for a URL without one, and a token signed for port `-1` is rejected.
2. The region of the RDS instance.
3. The AWS SDK's default chain: environment variables, then the shared profile, then web identity (EKS), then container or instance credentials.

`binds = [HikariCredentialsProvider::class]` is required. Without it, the battery doesn't find the bean, uses the empty `database.password`, and the database rejects the login.

Then configure the pool:

```yaml
database:
  url: jdbc:postgresql://orders.abc123.eu-central-1.rds.amazonaws.com:5432/orders?sslmode=require
  user: orders_app
  maxLifetimeMs: 840000   # 14 minutes, below the 15-minute token lifetime
```

`password` stays empty.

## How it works at runtime

Whenever HikariCP opens a connection, it asks the provider for credentials. The provider signs a fresh token with the current AWS credentials and returns it as the password. Signing happens locally with SigV4, so there's no extra network call to AWS per connection.

A token is valid for 15 minutes, but RDS checks it only when the connection is opened. An open connection keeps working after its token expires. The provider's own documentation still recommends keeping `maxLifetimeMs` below the token lifetime, so no connection outlives its credentials. The default `maxLifetimeMs` is 30 minutes, which is why the example above sets 14 minutes.

The provider caches nothing. A new token per connection means credential rotation (the pod's role credentials refreshing, for example) is picked up with the next connection, without a restart.

IAM authentication requires TLS. A connection without it is rejected, so the JDBC URL needs `sslmode=require`, or `verify-full` to also check the server's certificate.

## Troubleshooting

**`PAM authentication failed for user "orders_app"`**

RDS reports every IAM authentication failure with this one message: a missing `rds_iam` grant, a missing or wrong `rds-db:connect` policy, a token signed for a different host or port, or expired AWS credentials. Check them in that order. The policy's resource must name the instance's resource ID and the exact user, and the host in `database.url` must be the one the token was signed for. An RDS Proxy or a custom DNS name in front of the instance counts as a different host.

**The boot fails with `SdkClientException: Unable to load credentials from any of the providers in the chain`**

HikariCP opens its first connection while the pool is created, during startup. If the AWS credential chain finds no credentials, the provider throws before the database is even contacted, and the boot aborts. Locally, that usually means no `AWS_PROFILE` or expired SSO credentials. On EKS, it means the service account isn't annotated with the IAM role.

## Security notes

- **The IAM role is now the database password.** Anyone who can assume the role, or read its credentials from the instance metadata, can connect as `orders_app`. Scope `rds-db:connect` to one user on one instance, never `dbuser:*/*`.
- **Use TLS that checks the certificate.** `sslmode=require` encrypts the connection but accepts any certificate. `verify-full` with the RDS CA bundle also protects the token in transit against a man in the middle.
- **Keep `rds_iam` users separate from password users.** A user with the `rds_iam` role can't log in with a password, so keep a separate, tightly held password user for emergencies. Don't share it with the application.
