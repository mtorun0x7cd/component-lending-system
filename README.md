<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/social_preview_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/social_preview_light.png" />
    <img src="docs/social_preview_light.png" alt="Component Lending System" width="880" />
  </picture>
</p>

# Component Lending System

> Web-based inventory and lending platform for the electronic components of a university embedded-systems lab, designed for operation on a Raspberry Pi within the campus network.

[![Code: no licence](https://img.shields.io/badge/Code-no%20licence-1D4ED8?style=flat)](NOTICE) [![Files of 2026: MIT](https://img.shields.io/badge/Files%20of%202026-MIT-1D4ED8?style=flat)](LICENSES/MIT.txt) [![Status: Inactive](https://img.shields.io/badge/Status-Inactive-1D4ED8?style=flat)](https://www.repostatus.org/#inactive)

> **Archived.** A record of a completed student team project, kept for reference and not developed further. See [`SECURITY.md`](SECURITY.md) for scope and known limitations.

---

## Overview

The **Component Lending System** (*Bauteilverwaltung*) is a PHP web application for managing the lending of electronic components in the Embedded Systems (*Eingebettete Systeme*) lab at TH Köln. Students building microcontroller prototypes, for example on the STM32 Nucleo F401RE, borrow microcontroller modules, sensors, actuators, and passive components from the lab. The system replaces manual tracking with a self-service web interface covering the designed lending lifecycle: browsing the catalogue, reserving items through a shopping cart, checkout, issue, and return; the note at the end of [Features](#features) records which of these the source implements.

The application implements role-based access control over four tiers (*Neu* → *Student* → *Moderator* → *Administrator*) [2], a normalised MySQL schema whose triggers recalculate available stock on each lending transaction, and a Bootstrap 4 responsive frontend. It was designed for operation on a Raspberry Pi inside the TH Köln campus network (*Hochschulnetz*), reachable on campus or over VPN (constraint LC10).

The repository carries the project's documentation in AsciiDoc, structured on the TH Köln SYP documentation template and covering requirements engineering (17 use cases, LF01–LF17), system specification, and architecture; the architecture chapters follow the arc42 context, building-block, runtime, and deployment views. This is an archived academic team deliverable, retained for reference; it is not maintained and is not suitable for production use (see [Security](#security)).

### Known defects

Each defect below was found by reading the sources as kept in this repository; the application was not run for this archive.

- **The search field does nothing.** 16 of the 19 pages render a search form in the navigation bar; the form has no action and its input has no name, so a search sends nothing the application reads. Full-text search (LF12) is not implemented.
- **Changes run before the role check.** Seven admin pages write to the database on a POST request at the top of the file: `admin_bau_bearbeiten.php`, `admin_bau_hinzu.php`, `admin_bau_loeschen.php`, `admin_loeschen.php`, `admin_meldebestand.php`, `admin_moderator_hinzufuegen.php` and `admin_ueberpruefen.php`. The role check comes later in the page and redirects only when a session exists, so a POST request without a session changes the database. `warenkorb.php` has the same order: it books the components in the cart before it turns away an account that is not approved yet.
- **Moderators can do what LF01 reserves to the administrator.** The same check, `$_SESSION["id"] < 3`, gates all seven admin pages, and the moderator group has the ID 3, so a moderator can promote users to moderator and delete any account that has no lending. The database refuses to delete an account with a lending, because the table `ausleihe` refers to it.
- **Queries are built from request data.** The queries put request data into their text by string interpolation; the sources contain no prepared statement. The login query in `einloggen.php` takes the campus ID from the request before any session exists.
- **Registration shows the password in clear text.** After a successful registration, `neu_hier.php` prints the new campus ID and the password as entered.
- **Password reset is a stub.** `passwort_vergessen.php` and `passwort_zurueck_setzen.php` handle a POST request with a `// ToDo` comment only.
- **A lending never leaves its first status.** `warenkorb.php` writes the status *Offen*, and no other file writes a status or deletes a line item, so the trigger that restores stock on return (`stueckzahl_calc_add_trig`) never fires.
- **The cart is never emptied.** `warenkorb.php` keeps the selection after the checkout, although LF09 asks for it to be reset, so a second click books the same components again. The stock is checked only when a component enters the cart, so the available stock can fall below zero.
- **A negative quantity is accepted.** `inventar.php` refuses only a quantity above the available stock; one below zero raises the available stock at the checkout.
- **Editing a component erases its description.** The form in `admin_bau_bearbeiten.php` puts the present description into a `value` attribute, which a `textarea` ignores. The field is therefore empty, and saving the form overwrites the description.

## Context

| Dimension | Detail |
| :--- | :--- |
| **Institution** | TH Köln (Technische Hochschule Köln) |
| **Programme** | Computer Science & Engineering, B.Sc. |
| **Course** | Systementwurfs-Praktikum (SYP), Systems Design Lab |
| **Semester** | Winter 2019/20 |
| **Type** | Team of three |

The project was carried out by a student team of three; Mert Torun, who keeps this archive, was one of them. The other members are not named here, because that is for each of them to decide. A member who wants to be named, objects to the publication or wants a part removed can write to Mert Torun; the [Contact](https://mtorun0x7cd.com/contact) page of his website says how. In the schedule and the responsibility matrix under `docs/wiki/projekt/` the other two stand as `mitglied2` and `mitglied3`.

## Features

- **Component catalogue**: browse the lab's components with descriptions, total and available stock, storage location (room and cabinet), and the stored photo filename, datasheet URL, and EAGLE library reference, all rendered as text rather than as images or hyperlinks; the reorder threshold is not shown in this view; it is set on the component add and edit forms and listed on the administrative shortage page
- **Shopping-cart lending**: add components to a cart, check out to create a lending request, and reserve stock automatically via a database trigger
- **Role-based access control**: four tiers (*Neu* → *Student* → *Moderator* → *Administrator*) with hierarchical permissions
- **Inventory management**: add, edit, and delete components; set the reorder threshold (*Meldebestand*); track total versus available stock
- **Reorder alerts**: minimum-stock thresholds drive a shortage list for restocking
- **User administration**: approve student registrations, promote users to moderator, and delete accounts; the source gates all three on the same moderator-or-above check rather than the administrator-only rule the requirements specify (LF01)
- **Lending lifecycle**: the schema models a status progression *Offen* → *In Bearbeitung* → *Ausgegeben* → *Ueberfaellig* → *Zurueckgegeben* with due dates; the application creates requests in the *Offen* state and computes the return-by date
- **Responsive UI**: Bootstrap 4.3.1 navigation bar with a mobile-friendly collapsible menu

> The requirements specify further capabilities that are unimplemented in this source. Specified as mandatory: full-text search (LF12), the PDF issue list (LF09), the inventory listing (LF14), and email notification of overdue borrowers (LF13); the navigation bar's search field is rendered on 16 of the 19 pages but is inert. Specified as optional: barcode handling (LF15–LF17), the purchase list (LF11), booking in several components at once (LF06), the upload of a picture (an option within LF05), and cart editing (LF08), so a cart cannot be amended once items have been added. Also missing are the choice by category (LF07) and the notice to the administrator when a component reaches its reorder threshold (LF09). Self-service password reset is scaffolded in the schema and left as a stub. The admin-side issue, return, and overdue transitions shown in the lifecycle diagram below are likewise specified but not wired up: the application writes only the *Offen* status, so the status-advancing flow and the return-time stock-restoring trigger (`stueckzahl_calc_add_trig`) are not exercised.

## Architecture

The documentation specifies a three-tier layered architecture with one component per layer: **WebUI** (presentation), **AusleihService** (logic), and **AusleihDataAccess** (data access). The source does not separate these layers: its pages hold markup, logic and queries in the same file, and none of the three names occurs in it.

```text
┌─────────────────────────────────────────────┐
│              Presentation (WebUI)           │
│         PHP + HTML5 + CSS3 + Bootstrap      │
│          (Browser ← HTTP → Web server)      │
├─────────────────────────────────────────────┤
│               Logic (AusleihService)        │
│       Session handling, lending rules,      │
│       role checks, request processing       │
├─────────────────────────────────────────────┤
│           Data Access (AusleihDataAccess)   │
│       MySQL (bauteilverwaltung database)    │
│        tables, triggers, foreign keys       │
└─────────────────────────────────────────────┘
            Raspberry Pi, TH Köln LAN
```

### Database Design

The implemented schema in [`sql/bauteilverwaltung.sql`](sql/bauteilverwaltung.sql) consists of five tables:

| Table | Purpose |
| ------- | --------- |
| `benutzergruppen` | Role definitions (*Neu*, *Student*, *Moderator*, *Admin*) |
| `benutzer` | User accounts keyed by campus ID, with bcrypt-hashed passwords and password-reset fields |
| `artikel` | Component catalogue: part number, stock and available stock, photo, EAGLE library, storage location, reorder threshold |
| `ausleihe` | Lending transactions with a status lifecycle and due date |
| `ausleihposition` | Line items linking a lending transaction to specific components and quantities |

Two triggers maintain `artikel.stueckzahl_verfuegbar` (available stock) without application-layer bookkeeping [1]: `stueckzahl_calc_sub_trig` decrements it before an `INSERT` on `ausleihposition`, and `stueckzahl_calc_add_trig` increments it before a `DELETE`. The implemented `benutzer` table folds the user password in directly; the specification models it as a separate `benutzerpasswort` entity. See [`sql/sql_scheme.PNG`](sql/sql_scheme.PNG) for the ER diagram. Three umlauts in the schema's comments survive only as U+FFFD replacement characters; the intended words are `für` (lines 39 and 40) and `ändert` (line 94).

#### Entity-Relationship Diagram (ERD)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#EFF6FF', 'primaryBorderColor': '#2563EB', 'lineColor': '#2563EB', 'textColor': '#0F172A' }}}%%
erDiagram
    benutzergruppen {
        INT id PK
        VARCHAR name
    }
    benutzer {
        VARCHAR campusid PK
        INT id FK
        VARCHAR passwort
        VARCHAR vorname
        VARCHAR nachname
        VARCHAR passwortcode
        TIMESTAMP passwortcode_time
        VARCHAR email
    }
    artikel {
        INT teilenummer PK
        VARCHAR name
        VARCHAR link
        VARCHAR beschreibung
        INT stueckzahl
        INT stueckzahl_verfuegbar
        VARCHAR foto
        VARCHAR eaglebib
        VARCHAR lager_raum
        VARCHAR lager_schrank
        INT meldebestand
        BOOLEAN rueckgabe_noetig
    }
    ausleihe {
        INT ausleihid PK
        VARCHAR campusid FK
        DATE ausgegeben_am
        DATE zurueckzugeben_bis
        ENUM status
    }
    ausleihposition {
        INT ausleihpositionid PK
        INT ausleihid FK
        INT teilenummer FK
        INT stueckzahl
    }

    benutzergruppen ||--o{ benutzer : classifies
    benutzer ||--o{ ausleihe : places
    ausleihe ||--|{ ausleihposition : contains
    artikel ||--o{ ausleihposition : "included in"
```

#### Lending Lifecycle Sequence Diagram

The sequence below combines the status values the schema defines in [`sql/bauteilverwaltung.sql`](sql/bauteilverwaltung.sql) with the behavioural specification in [`02_verhalten.asciidoc`](docs/wiki/system/02_spezifikation/02_verhalten.asciidoc), which models other states: `bearbeitung`, `speicherung`, `verworfen`, `ausgeliehen` and `geschlossen`, with none for an overdue lending; the architecture chapter's runtime view covers only item selection and issue-list output. As noted above, the admin-side issue and return transitions are not implemented in this source.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#EFF6FF', 'primaryBorderColor': '#2563EB', 'lineColor': '#2563EB', 'textColor': '#0F172A' }}}%%
sequenceDiagram
    autonumber
    actor U as User
    participant S as System/Cart
    actor A as Admin/Moderator

    U->>S: Add components to cart
    U->>S: Checkout request
    Note over S: Creates an 'Offen' lending request<br/>and reserves stock (trigger)
    S-->>U: Confirm checkout

    A->>S: Review 'Offen' lending requests
    A->>S: Approve and issue components
    Note over S: Transitions status to 'Ausgegeben'
    A->>U: Hand over physical components

    U->>A: Return physical components
    A->>S: Process return in the system
    Note over S: Transitions status to 'Zurueckgegeben'<br/>and restores stock (trigger)
    S-->>A: Confirm return processed
```

## Tech Stack

| Category | Technologies |
| ---------- | ------------- |
| Language | PHP 7 (procedural, `mysqli`; sources are linted under PHP 8.2 in CI) |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3, Bootstrap 4.3.1, jQuery 3.3.1 |
| Auth | bcrypt password hashing (`password_hash` / `password_verify`) |
| Target platform | Raspberry Pi, TH Köln campus network |
| Documentation | AsciiDoc wiki on the TH Köln SYP documentation template |

## Project Structure

```text
component-lending-system/
├── src/                            # PHP application source
│   ├── config.php                  # Database connection configuration
│   ├── home.php                    # Landing page with login modal
│   ├── inventar.php                # Component catalogue / inventory browser
│   ├── warenkorb.php               # Shopping cart for lending requests
│   ├── labor.php                   # Lab information page
│   ├── kontakt.php                 # Contact page
│   ├── einloggen.php               # Authentication handler
│   ├── ausloggen.php               # Session logout
│   ├── neu_hier.php                # New-user registration
│   ├── passwort_vergessen.php      # Password-reset request (stub)
│   ├── passwort_zurueck_setzen.php # Password-reset handler (stub)
│   ├── admin.php                   # Admin dashboard
│   ├── admin_bau_hinzu.php         # Add component
│   ├── admin_bau_bearbeiten.php    # Edit component
│   ├── admin_bau_loeschen.php      # Delete component
│   ├── admin_meldebestand.php      # Reorder-threshold management
│   ├── admin_ueberpruefen.php      # Approve student registrations
│   ├── admin_moderator_hinzufuegen.php  # Promote user to moderator
│   └── admin_loeschen.php          # Delete user accounts
├── sql/
│   ├── bauteilverwaltung.sql       # Complete database schema with triggers
│   └── sql_scheme.PNG              # Entity-relationship diagram
├── bilder/                         # Static assets
│   ├── components/                 # One sample photo, unreferenced by the sources
│   ├── icons/                      # UI icons (cart, login, logout, logo)
│   └── lab/                        # Lab photos
├── docs/
│   ├── wiki/                       # AsciiDoc system & project documentation
│   ├── presentations/              # Prototype & final-product slides (PDF)
│   ├── social_preview.svg          # Repository header graphic (source)
│   ├── social_preview_light.png    # Header graphic, light theme
│   ├── social_preview_dark.png     # Header graphic, dark theme
│   ├── social_card.png             # Social-preview card
│   └── render.sh                   # Header graphic render script
├── .github/                        # CI workflows, funding
├── CITATION.cff
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSES/
│   └── MIT.txt                     # MIT License of the files written in 2026
├── NOTICE                          # Terms of each path, third-party material, edits
└── README.md
```

## Getting Started

### Prerequisites

- PHP 7.0+ with the `mysqli` extension
- MySQL 5.7+ or MariaDB 10.x
- A web server with PHP (Apache with `mod_php`, or nginx with php-fpm)

### Database Setup

```bash
mysql -u root -p < sql/bauteilverwaltung.sql
```

This creates the `bauteilverwaltung` database with all tables, triggers, the role seed data, and a default administrator account (`admin` / `admin`). The script begins with `DROP DATABASE IF EXISTS bauteilverwaltung` and discards an existing database of that name.

The application needs a database user of its own. Replace the two placeholders and use the same values in `config.php` below:

```bash
mysql -u root -p -e "
  CREATE USER '<db-user>'@'localhost' IDENTIFIED BY '<db-password>';
  GRANT SELECT, INSERT, UPDATE, DELETE ON bauteilverwaltung.* TO '<db-user>'@'localhost';"
```

A new installation of MariaDB 10.4 or later has no password for `root`; there, `sudo mysql` takes the place of `mysql -u root -p`.

### Application Setup

The image assets were regrouped into `icons/`, `lab/` and `components/` when this archive was published, while the sources still address the original layout (`bilder/logo.svg`, `bilder/labor/1.jpg`). The copy step below restores the layout the sources expect; a verbatim copy of the tree leaves every image in the deployed UI broken.

1. Copy the application into your web server's document root:

   ```bash
   mkdir -p /var/www/html/bilder
   cp src/*.php /var/www/html/
   cp bilder/icons/* /var/www/html/bilder/
   cp -r bilder/lab /var/www/html/bilder/labor
   ```

2. Edit the connection constants in the deployed `/var/www/html/config.php`; the committed values are placeholders:

   ```php
   define('DB_SERVER', '<db-host>');
   define('DB_USERNAME', '<db-user>');
   define('DB_PASSWORD', '<db-password>');
   define('DB_NAME', 'bauteilverwaltung');
   ```

3. Open the application at `http://<server-ip>/home.php`.

### Raspberry Pi Deployment (example)

```bash
sudo apt update && sudo apt install apache2 php php-mysqli mariadb-server -y
sudo systemctl enable apache2 mariadb
sudo mysql < sql/bauteilverwaltung.sql
sudo mkdir -p /var/www/html/bilder
sudo cp src/*.php /var/www/html/
sudo cp bilder/icons/* /var/www/html/bilder/
sudo cp -r bilder/lab /var/www/html/bilder/labor
# then create the database user and set the connection constants in /var/www/html/config.php, as above
```

### Default Credentials

| Role | Campus ID | Password |
| --- | --- | --- |
| Admin | `admin` | `admin` |

> The application provides no password-change flow; the seeded credential can only be replaced in the database directly, e.g. `UPDATE benutzer SET passwort = '<bcrypt hash>' WHERE campusid = 'admin';`.

## Documentation

The documentation lives in [`docs/wiki/`](docs/wiki/); [`docs/wiki/alldocs.asciidoc`](docs/wiki/alldocs.asciidoc) is the master file that assembles every chapter into one document:

| Document | Description |
| ---------- | ------------- |
| [Requirements](docs/wiki/system/01_anforderungen/) | Overview, actors, 17 use cases (LF01–LF17), data requirements, quality attributes, and constraints |
| [Specification](docs/wiki/system/02_spezifikation/) | Data schema, behavioural specification, and interface definitions |
| [Architecture](docs/wiki/system/03_architektur/) | Context, component breakdown (WebUI → AusleihService → AusleihDataAccess), runtime views, and deployment topology |
| [Project Management](docs/wiki/projekt/) | Timeline and responsibility matrix; the test-protocol chapter records that no formal test protocol was produced |
| [Presentations](docs/presentations/) | Prototype and final-product presentation slides (PDF), without the title slide and the closing slide of each deck |

Render the assembled document with `asciidoctor -r asciidoctor-diagram docs/wiki/alldocs.asciidoc`; the embedded PlantUML blocks require Asciidoctor, asciidoctor-diagram, PlantUML, and Graphviz.

The wiki landing page (`docs/wiki/home.asciidoc`) and the user- and development-guide sections under `04_benutzer/` are unedited stubs from the TH Köln SYP documentation template; the template link they carry points at an internal university host and no longer resolves. The chapter cross-references are kept in the GitLab-wiki form the original repository used (`link:`, addressing a wiki page path) and therefore do not resolve in the assembled document.

## References

[1] Oracle Corporation, "MySQL 5.7 Reference Manual :: Trigger Syntax and Examples," *MySQL Documentation*, 2019. [Online]. Available: <https://dev.mysql.com/doc/refman/5.7/en/trigger-syntax.html>

[2] D. F. Ferraiolo, R. Sandhu, S. Gavrila, D. R. Kuhn, and R. Chandramouli, "Proposed NIST Standard for Role-Based Access Control," *ACM Transactions on Information and System Security*, vol. 4, no. 3, pp. 224–274, 2001.

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff); GitHub renders a *Cite this repository* action from it.

## Security

This is an archived academic project and is not actively maintained. The application predates any security review and contains vulnerability classes typical of a 2019 student web project (SQL injection, broken access control, and unescaped output among them); the database credentials in `src/config.php` are placeholders, not live secrets. See [`SECURITY.md`](SECURITY.md) for details. Do not deploy it on an untrusted network or against real data.

## Licence

The sources under `src/` and `sql/` and the project documentation under `docs/wiki/` and `docs/presentations/` are the work of the student team, the documentation on a template of the course; the origin of the images that came with the project is not recorded. The copyright lies with those who wrote these files, and this repository gives no licence for any of them. The first public states of this repository and the release v1.0.0 carried the MIT License in the name of Mert Torun alone; it gave no right to the work of others, which only those who wrote it can license. The TH Köln mark, the logos on the slides and the laboratory and product photographs belong to their owners. The files written for this repository in 2026, this README among them, are under the [MIT License](LICENSES/MIT.txt). [`NOTICE`](NOTICE) lists them and maps each path to its terms.

## Contact

**Mert Torun, M.Sc.**: Verification of Safety-Critical Systems · Information Security

The [Contact](https://mtorun0x7cd.com/contact) page of my website says how to reach me.
