# Power-mic

Wersja mikroserwisowa projektu `power`: `backend` (Spring Boot 2.3), `frontend` (Angular + Keycloak), `authorization-server` (wbudowany Keycloak), MySQL i Redis w `docker-compose.yml`.

## Uruchomienie

    cp .env.example .env     # ustaw DB_PASSWORD
    docker compose up --build

Dane logowania administratora wbudowanego Keycloaka i sekrety klientów w `authorization-server/src/main/resources/gliwson-realm.json` to wartości deweloperskie — zmień je przed jakimkolwiek wdrożeniem.

Projekt z 2020 r.; zależności są po końcu wsparcia.
