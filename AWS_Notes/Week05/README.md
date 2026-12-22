# Week 05 — LAMP Stack and PHP Database Connection

**Class date:** 2026-10-06 (Tuesday)

[Previous week](../Week04/README.md) | [Course index](../README.md) | [Next week](../Week06/README.md)

## LAMP architecture
LAMP means Linux, Apache, MySQL/MariaDB and PHP. Apache handles HTTP, PHP executes the server-side code, and the database stores information. In a two-tier AWS design, the web instance is public-facing while the database instance is private.

## Web server preparation
Reuse the Apache User Data script from Week 3 and install PHP and extensions:

```bash
sudo apt update
sudo apt install -y php libapache2-mod-php php-mysql php-mbstring php-gd php-xml php-curl php-zip
php -v
sudo systemctl restart apache2
```

Create a simple PHP page to test that Apache processes PHP:

```php
<?php echo "PHP version: " . PHP_VERSION; ?>
```

## Database setup
```sql
USE testdb;
CREATE TABLE addrbook (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  phone VARCHAR(30)
);
INSERT INTO addrbook (name, phone) VALUES ('Example Student', '000-000');
SELECT name, phone FROM addrbook;
```

## Connecting PHP to the database
Store credentials securely outside the public document root or use a secret manager. This example uses environment variables; configure them for the actual Apache/PHP process.

```php
<?php
$conn = new mysqli(
    getenv('DB_HOST'), getenv('DB_USER'),
    getenv('DB_PASSWORD'), 'testdb'
);
if ($conn->connect_error) {
    http_response_code(500);
    exit('Database connection failed');
}
echo 'connect OK!<br>';
$result = $conn->query('SELECT name, phone FROM addrbook');
while ($row = $result->fetch_assoc()) {
    echo htmlspecialchars($row['name']) . ' - ' .
         htmlspecialchars($row['phone']) . '<br>';
}
$conn->close();
?>
```

Save as `db.php` and open `http://PUBLIC_IP/db.php`. If the connection fails, check the private database IP, inbound TCP 3306 security group, bind address, grants and the MariaDB service.

## Related final-exam practice
These later local VM screenshots illustrate PHP execution and database-backed web output, not the original AWS class deployment.

![PHP version output](../assets/final-php-version.png)

![MySQL data displayed on a web page](../assets/final-mysql-page.png)

Reference from class: [Ubuntu Apache, MariaDB and PHP setup](https://polinwei.com/ubuntu-server-seetup-apache-mariadb-php/).
