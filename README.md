# NestRent — Full Web + Java + MySQL Project

This project combines the uploaded NestRent HTML dashboard with a Java 17 HTTP API and MySQL database. The browser never connects directly to MySQL: it sends JSON requests to Java, and Java uses JDBC to access `mydb`.

## Project structure

```text
NestRent-Full/
├── database/nestrent.sql
├── src/main/java/com/nestrent/
│   ├── Database.java
│   └── NestRentServer.java
├── src/main/resources/static/
│   ├── index.html
│   └── integration.js
└── pom.xml
```

## Requirements

- JDK 17 or later
- Apache Maven 3.9 or later
- MySQL Server 8.0+ and MySQL Workbench
- VS Code (recommended) with Extension Pack for Java

## 1. Prepare the MySQL database

1. Start MySQL Server and open MySQL Workbench.
2. Open `database/nestrent.sql` in Workbench.
3. **Important:** the script drops and recreates the eight NestRent tables. Back up any existing records first. If you already have important data in `mydb`, do not run the drop/recreate section; compare the table definitions and apply only the missing changes.
4. Execute the script and confirm that `mydb` contains these eight tables:
   `renters`, `room`, `reservation`, `rent`, `transactions`, `payment_method`, `proof`, and `checklog`.

## 2. Configure the MySQL login

Defaults are:

- URL: `jdbc:mysql://localhost:3306/mydb`
- Username: `root`
- Password: blank

If your MySQL password is not blank, set environment variables before launching the server.

**Windows PowerShell (current terminal only):**

```powershell
$env:NESTRENT_DB_USER = "root"
$env:NESTRENT_DB_PASSWORD = "YOUR_MYSQL_PASSWORD"
$env:NESTRENT_DB_URL = "jdbc:mysql://localhost:3306/mydb?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Manila"
```

Do not put real passwords in source code or commit them to Git.

## 3. Open the project in VS Code

1. Extract `NestRent-Full.zip`.
2. In VS Code choose **File → Open Folder** and select the `NestRent-Full` folder (the one containing `pom.xml`).
3. Open **Terminal → New Terminal**.
4. Confirm Java and Maven are installed:

```bash
java -version
mvn -version
```

## 4. Run NestRent

In the VS Code terminal, run:

```bash
mvn clean compile
mvn exec:java
```

Wait for `NestRent is running at http://localhost:8080`. If the console reports a MySQL connection failure, check that MySQL is running, `mydb` exists, and your username/password are correct.

Open this address in Chrome or Edge:

**http://localhost:8080**

Keep the terminal running while using the web app. Press `Ctrl+C` in that terminal to stop the Java server.

## 5. Build a runnable JAR (optional)

```bash
mvn clean package
java -jar target/nestrent-full-1.0.0.jar
```

The server uses port 8080 by default. To change it, set `PORT` before running, for example in PowerShell: `$env:PORT = "8090"`.

## Included modules and database mapping

| Dashboard area | MySQL table(s) |
|---|---|
| Rooms | `room` |
| Renters | `renters` |
| Reservations | `reservation` |
| Rentals | `rent` |
| Payments | `transactions`, `payment_method`, `proof` |
| Payment checklog | `checklog` |
| Overview | Aggregated records from the tables above |

The browser bridge loads data from MySQL when the page opens. The existing room, renter, reservation, rental, and payment forms are connected to Java API calls. Recording a payment creates a transaction, payment-method row, proof reference, and pending checklog entry. Reservation and payment status changes are persisted to MySQL.

## REST API reference

Base URL: `http://localhost:8080/api`

- `GET /health` — checks database connectivity
- `GET /tables` — lists supported table names
- `GET /{table}` — lists rows
- `POST /{table}` — inserts a row
- `PUT /{table}/{primaryKey}` — updates supplied fields
- `DELETE /{table}/{primaryKey}` — deletes a row

Supported table names are exactly the eight names listed above. Table and column names are allowlisted in Java; values are sent through prepared statements. Foreign-key and unique-key errors are returned as readable API errors.

## Notes and current scope

- This is a local-development project, not a production-hosted service.
- It does not include user login/roles. Do not expose the server publicly or store real sensitive renter data until authentication, authorization, HTTPS, backups, and production security controls are added.
- The `proof.attach_image` column stores a file path/reference only; this version does not implement binary image upload.
- The HTML template uses Tailwind CDN and Google Fonts, so those external assets need an internet connection. The core HTML, JavaScript, Java API, and MySQL service run locally.
- Foreign-key columns must reference existing records. Create a renter and room before making a reservation; create a rental before recording its payment.
- The schema follows the eight-table structure represented in the supplied Java project. If your existing Workbench schema differs, back it up and reconcile the DDL before running it.
