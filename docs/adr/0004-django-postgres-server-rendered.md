# Django + PostgreSQL, server-rendered

Built as a Django monolith with PostgreSQL and server-rendered templates (HTMX where needed), deployed as a Docker Compose stack on a VM inside the university network — grade data must remain on university-controlled infrastructure, so cloud hosting is off the table. Chosen over an API + SPA split because a small chair-internal tool gains more from Django's built-in auth and admin than from a second frontend codebase: local accounts now, django-auth-ldap as the already-decided LDAP path later.
