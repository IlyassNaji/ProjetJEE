# ProjetJEE: TOTP two-factor authentication web app

A Java EE (Servlets / JSP) web application that adds TOTP two-factor authentication (Google Authenticator compatible) on top of email and password login, with bcrypt-hashed passwords stored in MySQL.

> **Context:** project for a JEE (Java EE web development) course.

## Features

- **Registration**: email + password; the password is hashed with bcrypt; a random 160-bit TOTP secret (`SecureRandom`, Base32) is generated per user.
- **2FA enrolment**: builds the standard `otpauth://totp/...` URI and shows the secret so the user can add it to Google Authenticator or any TOTP app (a ZXing QR-code helper is included).
- **Login**: email, password and the current 6-digit TOTP code in one form; a session is created only when both factors are valid.
- **Dashboard** for the authenticated user; 30-minute session timeout.
- **Connection pooling** with HikariCP and parameterized queries through `PreparedStatement`.

## Architecture

```mermaid
sequenceDiagram
    actor U as User
    participant R as RegisterServlet
    participant L as LoginServlet
    participant D as UserDAO (HikariCP)
    participant DB as MySQL
    U->>R: POST /register (email, password)
    R->>D: findByEmail / saveUser (bcrypt hash, TOTP secret)
    D->>DB: INSERT users
    R-->>U: qrcode.jsp (otpauth URI + secret)
    U->>L: POST /login (email, password, TOTP code)
    L->>D: findByEmail
    L->>L: BCrypt.checkpw + compare TOTP
    L-->>U: dashboard.jsp (session) or error
```

## Tech stack

Java 23, Servlet 4.0 / JSP 2.3, JSTL, Maven (WAR), Tomcat, MySQL 8, HikariCP, jBCrypt, `de.taimos:totp`, Apache Commons Codec, ZXing, Bootstrap 5.

## Run locally

1. Create the database:

   ```sql
   CREATE DATABASE totp_auth;
   USE totp_auth;
   CREATE TABLE users (
     id          BIGINT AUTO_INCREMENT PRIMARY KEY,
     email       VARCHAR(255) NOT NULL UNIQUE,
     password    VARCHAR(60)  NOT NULL,
     secret_key  VARCHAR(64)  NOT NULL
   );
   ```

2. Adjust the JDBC URL and credentials in `src/main/java/com/example/utils/DatabaseConfig.java` (default: `root`, no password, `localhost:3306`).
3. Build and deploy to Tomcat 9 (javax namespace):

   ```bash
   mvn clean package
   cp target/ProjetJEE-1.0-SNAPSHOT.war $CATALINA_HOME/webapps/
   ```

4. Open `http://localhost:8080/ProjetJEE-1.0-SNAPSHOT/`, register, add the secret to your authenticator app, then log in.

## Screenshots

| Register | 2FA setup | Login with code |
| --- | --- | --- |
| _screenshot placeholder_ | _screenshot placeholder_ | _screenshot placeholder_ |

## Security notes

Done right: bcrypt password hashing with per-user salt, `SecureRandom` 160-bit TOTP secrets (RFC 6238 compatible), prepared statements against SQL injection, and a generic "Invalid credentials" message so emails cannot be enumerated at login.

Known limitations, and what I would change:

- **TOTP secrets are stored in plaintext**; encrypt them at rest (AES-GCM with a key outside the database).
- **Brute force**: there is no rate limiting or lockout on the password and TOTP steps, and a 6-digit code can be brute forced without one.
- **Replay and clock drift**: only the current 30-second window is accepted (no ±1 step tolerance), and a used code is not blacklisted, so it stays valid until the window ends.
- **Session fixation**: the session ID should be renewed (`changeSessionId()`) after login, with `HttpOnly`/`Secure` cookies and CSRF tokens on forms.
- **Configuration**: database credentials are hard-coded; move them to environment variables or a JNDI DataSource.
- The QR code image endpoint (`/qrcode`) is not mapped yet, so enrolment currently uses the displayed secret.
