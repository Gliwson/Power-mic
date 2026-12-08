# Power-mic

Projekt (2020): system zarządzania elektrowniami – backend Spring Boot 2.3 (JPA, Liquibase, Redis cache, Keycloak), osobny serwer autoryzacji (wbudowany Keycloak, Spring Boot 2.2) i frontend Angular 9.

## Moduły

| Katalog | Opis | Port |
| --- | --- | --- |
| `backend/` | REST API (`/power`), MySQL (profil `prod`) lub H2 (profil `dev`) | 8080 |
| `authorization-server/` | wbudowany Keycloak, realm z `gliwson-realm.json` | 8083 |
| `frontend/` | Angular 9 (nginx) | 4200 |

## Uruchomienie (Docker Compose)

```bash
cp .env.example .env      # ustaw hasła
(cd backend && mvn -DskipTests package)
(cd authorization-server && mvn -DskipTests package)
docker compose up --build
```

## Konfiguracja

| Zmienna | Gdzie | Opis |
| --- | --- | --- |
| `MYSQL_ROOT_PASSWORD` | compose | hasło root MySQL (używane też przez backend) |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | backend, profil `prod` | połączenie z MySQL przy uruchomieniu bez compose |
| `KEYCLOAK_ADMIN_USER`, `KEYCLOAK_ADMIN_PASSWORD` | authorization-server | konto admina realmu master (bez hasła konto nie jest tworzone) |

Nie commituj pliku `.env`.
