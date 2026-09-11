# Security baseline

This rebuild is intentionally a static frontend: it contains **no SQL, database queries, PHP, or server-side form processing**, so there is no SQL injection surface in these files.

For the existing WordPress installation, SQL injection cannot honestly be declared eliminated without auditing the WordPress core, plugins, theme, custom PHP, REST/AJAX endpoints, and database permissions. When adding a backend, use parameterized queries/prepared statements, strict input validation, least-privilege DB credentials, CSRF protection, output encoding, rate limiting, and updated dependencies. Never concatenate user input into SQL.

Before production deployment, keep WordPress/core/plugins patched, remove unused plugins/themes, disable exposed debug settings, enforce HTTPS, use strong admin authentication, and run an authorized security scan/code audit.
