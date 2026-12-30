# Security policy

## Scope

This repository is an archived academic project (TH Köln, Systementwurfs-Praktikum (SYP), Winter 2019/20), retained for reference and portfolio purposes. It is **not under active development**, and no version receives functional or security updates. The application predates any security review and was written as a student exercise; it must not be deployed on an untrusted network or operated against real data.

## What to report privately

- A secret, a credential or personal data committed to this repository by mistake, in a file or in the history.
- A weakness in the workflows under `.github/` or in the hook under `.githooks/` that could let someone change what this repository runs or publishes.

## How to report

Write to [info@mtorun0x7cd.com](mailto:info@mtorun0x7cd.com), naming the file, the problem and how to see it. The repository is archived and read-only, so a report goes by e-mail.

## Known limitations

The source as written carries vulnerability classes typical of a 2019 PHP web project. They are known and recorded here for transparency, not as a maintenance backlog:

- **SQL injection.** Database access uses the procedural `mysqli` API with queries assembled by string interpolation of request data; there are no prepared statements or escaping anywhere. The login query (`einloggen.php`) is reachable pre-authentication and runs against the credential table.
- **Broken access control.** Privilege checks are duplicated per page rather than centralized. On the seven administrative pages that write to the database the state-changing query executes before the privilege gate is evaluated, and the gate is skipped entirely for a request that carries no session; there is no CSRF protection on state-changing forms. The three user-administration pages apply one identical moderator-or-above gate, so a moderator can promote users to moderator, which the requirements reserve to the administrator (LF01), and delete any account that has no lending, where the specification scopes the moderator to student accounts.
- **Cross-site scripting.** Database, session, and error values are emitted into HTML without output encoding (`htmlspecialchars` is applied only to form action attributes), allowing stored and reflected XSS.
- **Credential handling.** Passwords are hashed with bcrypt (`password_hash` / `password_verify`), but on successful registration the cleartext password is echoed back into the response.
- **Information disclosure.** A failed database connection prints the driver error to the client, and verbose SQL-failure messages are surfaced throughout.
- **Unimplemented flows.** The password-reset pages are stubs and there is no password-change flow anywhere in the application; the default `admin` account ships with the password `admin`, which can only be replaced by writing a new hash into the `benutzer` table directly.

For a modern equivalent, use parameterized queries (prepared statements or PDO), centralized authentication and authorization middleware, CSRF tokens, context-aware output encoding, and externalized secrets.

The committed database credentials in `src/config.php` are placeholders (`<db-host>`, `<db-user>`, `<db-password>`), not live secrets, and no live secrets are present in the repository. A placeholder that has the form of a credential, and the disclosed demo credential `admin`/`admin`, are documented as such in [`.gitleaks.toml`](.gitleaks.toml).

## What to expect

I will confirm receipt as soon as I have read your report. A fix is not guaranteed, because the project is archived.
