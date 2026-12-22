# Week 06 — Managed Databases, RDS and Serverless

**Class date:** 2026-10-13 (Tuesday)

[Previous week](../Week05/README.md) | [Course index](../README.md) | [Next week](../Week07/README.md)

## Serverless services
The teacher introduced serverless as a way to use AWS services without managing and provisioning the underlying servers ourselves. AWS is responsible for much of the infrastructure while the developer focuses on the application. Depending on the service, capacity may scale automatically and billing can be based on usage. It does not mean that physical servers do not exist.

## Amazon RDS
Relational Database Service (RDS) is a managed relational database. We choose an engine, credentials, instance configuration, networking and availability options while AWS handles many routine infrastructure tasks.

| EC2 database | RDS |
|---|---|
| Install and configure database manually | Managed database engine |
| Manage OS and storage ourselves | AWS handles underlying infrastructure |
| Connect with private IP | Connect using database endpoint |

### Practice connection
1. Create a database and select the engine used by the lab.
2. Place it in suitable subnets; keep it private for the web application.
3. Permit inbound TCP 3306 from the web server security group.
4. Copy the RDS endpoint (not a fixed IP).
5. Use a MariaDB/MySQL client to test the connection.

```bash
sudo apt install -y mariadb-client
mariadb -h RDS_ENDPOINT -P 3306 -u DB_USER -p
```

## Encrypted PHP connection
The teacher demonstrated mysqli with the AWS RDS CA bundle, loading `global-bundle.pem` and retrieving `SELECT VERSION()` and rows from `addrbook`. Download the correct CA bundle from the RDS certificate source, store it in a readable but appropriate location, and configure credentials separately.

```php
<?php
$db = mysqli_init();
$db->ssl_set(null, null, '/path/to/global-bundle.pem', null, null);
$db->real_connect(getenv('DB_HOST'), getenv('DB_USER'),
    getenv('DB_PASSWORD'), 'testdb', 3306, null, MYSQLI_CLIENT_SSL);
$result = $db->query('SELECT VERSION()');
echo htmlspecialchars($result->fetch_row()[0]);
$db->close();
?>
```

Ensure certificate and hostname verification are enabled in the client configuration; never bypass verification simply to make a connection succeed.

## Troubleshooting
The web server must be able to resolve and reach the RDS endpoint. Verify VPC connectivity, inbound rules, database status, permissions and CA-file access. Delete unused databases and review snapshots after the lab.
