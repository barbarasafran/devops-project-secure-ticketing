# Secure Event Ticketing Platform — DevSecOps projekt

Aplikacija za kupnju karata za evente, izgrađena kroz DevOps/DevSecOps ciklus:
kontejnerizacija, lokalni razvoj kroz Docker Compose, sigurnosno skeniranje slika
i (u 2. dijelu) orkestracija na Kubernetesu.

## Arhitektura

| Servis | Tehnologija | Port | Uloga |
|---|---|---|---|
| frontend | Node.js/Express | 3000 | Web UI za kupnju karata |
| api | Node.js/Express | 8080 | REST API (events, tickets, orders, healthz) |
| worker | Node.js | — | Pozadinska obrada narudžbi s Redis queuea |
| postgres | PostgreSQL 16 | 5432 | Perzistentna baza podataka |
| redis | Redis 7 | 6379 | Queue za asinkronu obradu narudžbi |

Tok podataka: **frontend → api → Redis queue → worker → PostgreSQL**

## Preduvjeti

- Docker Desktop (s uključenim WSL2 backendom na Windowsima)
- Git

## Pokretanje — lokalni razvoj

1. Kloniraj repozitorij i uđi u folder:
   \`\`\`
   git clone https://github.com/matej-basic/devops-project-app.git
   cd devops-project-app
   \`\`\`

2. Napravi lokalni `.env` fajl iz predloška:
   \`\`\`
   cp .env.example .env
   \`\`\`
   (na Windows PowerShellu: `Copy-Item .env.example .env`)

3. Pokreni cijeli stack jednom naredbom:
   \`\`\`
   docker compose up --build
   \`\`\`

   Ovo builda sve tri aplikacijske slike i pokreće ih zajedno s PostgreSQL-om i Redisom.
   Postgres podaci se čuvaju u named volumeu (`postgres_data`), pa preživljavaju restart.

4. Zaustavljanje stacka:
   \`\`\`
   docker compose down
   \`\`\`
   (dodaj `-v` ako želiš obrisati i volume s podacima baze: `docker compose down -v`)

## Validacija funkcionalnosti

Nakon `docker compose up --build`, provjeri:

- **Health check:** `GET http://localhost:8080/healthz` → `{"status":"ok","service":"api"}`
- **UI:** otvori `http://localhost:3000`, odaberi event, upiši email i količinu, klikni Purchase
- **Provjera narudžbe:** `GET http://localhost:8080/tickets/orders` → status narudžbe treba
  biti `"processed"` (dokaz da je worker uspješno pokupio poruku s queuea i zapisao je u bazu)

## Hot-reload za razvoj

Svaki servis mounta svoj `src` folder kao volume u compose.yaml, pa se promjene u kodu
odmah vide unutar kontejnera (potreban je restart procesa unutar kontejnera ili
`nodemon`, koji je već postavljen kao dev dependency).

## Sigurnost

Sve tri kontejnerske slike su izgrađene s:
- multi-stage buildom (odvojen build i runtime stage)
- minimalnom Alpine bazom
- non-root korisnikom (`USER node`)
- uklonjenim nepotrebnim npm/yarn alatima iz runtime slike

Detaljni rezultati sigurnosnog skeniranja (Trivy) nalaze se u [`SECURITY.md`](./SECURITY.md).

## Struktura projekta

\`\`\`
devops-project-app/
├── api/                  # REST API servis
├── frontend/             # Web UI servis
├── worker/               # Pozadinski worker
├── infra/postgres/       # SQL init skripta
├── compose.yaml          # Docker Compose definicija svih servisa
├── .env.example          # Predložak environment varijabli
├── SECURITY.md            # Sigurnosno izvješće (Trivy skeniranje)
└── README.md
\`\`\`