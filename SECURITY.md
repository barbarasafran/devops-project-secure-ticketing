# Sigurnosno izvješće — skeniranje kontejnerskih slika

## Alat
Skeniranje je provedeno alatom [Trivy](https://trivy.dev/) v0.74, koji provjerava:
- ranjivosti u OS paketima (Alpine Linux)
- ranjivosti u Node.js dependencyjima
- prisutnost secreta (lozinki/ključeva) unutar slike

## Metodologija
Sve tri slike (`ticketing-api`, `ticketing-frontend`, `ticketing-worker`) su prvo skenirane
u početnom stanju (samo multi-stage build, non-root korisnik), a zatim je runtime stage
dopunjen dodatnim hardening koracima, nakon čega je skeniranje ponovljeno.

## Rezultati — prije hardeninga

| Slika | OS ranjivosti | Node.js ranjivosti |
|---|---|---|
| ticketing-api | 30 (2 HIGH, 8 MEDIUM, 20 LOW) | 28 (1 CRITICAL, 17 HIGH, 7 MEDIUM, 2 LOW) |
| ticketing-frontend | 30 (2 HIGH, 8 MEDIUM, 20 LOW) | 27 (1 CRITICAL, 17 HIGH, 7 MEDIUM, 2 LOW) |
| ticketing-worker | 30 (2 HIGH, 8 MEDIUM, 20 LOW) | 27 (1 CRITICAL, 17 HIGH, 7 MEDIUM, 2 LOW) |

**Nalaz:** Velika većina Node.js ranjivosti (uključujući jedini CRITICAL nalaz, CVE-2026-59873
u paketu `tar`) nije bila povezana sa stvarnim ovisnostima aplikacije, već s **npm/yarn/corepack
alatima ugrađenima u službenu `node:20-alpine` baznu sliku**. Ti alati se u produkcijskom
kontejneru nikad ne koriste — aplikacija se pokreće direktno naredbom `node src/server.js`
(odnosno `node src/worker.js`), bez ikakvog pozivanja `npm` unutar kontejnera.

## Poduzete mjere hardeninga

1. `RUN apk upgrade --no-cache` u runtime stageu — ažurira OS pakete (uklonjeno je svih
   30 OS ranjivosti, uključujući `libcrypto3`/`libssl3` HIGH nalaze vezane uz OpenSSL).
2. Uklanjanje npm CLI-ja i pripadajućih alata (`npm`, `npx`, `corepack`, `yarn`) iz
   runtime slike — ovi alati nisu potrebni za rad aplikacije i predstavljaju nepotreban
   attack surface.
3. Koraci se izvode **prije** prebacivanja na `USER node` (non-root), jer je za brisanje
   sistemskih datoteka potreban root unutar build koraka.

## Rezultati — nakon hardeninga

| Slika | OS ranjivosti | Node.js ranjivosti |
|---|---|---|
| ticketing-api | 0 | 1 (LOW/MEDIUM — `uuid`) |
| ticketing-frontend | 0 | 0 |
| ticketing-worker | 0 | 0 |

## Preostali poznati nalaz

**CVE-2026-41907** — paket `uuid@10.0.0`, korišten u `api` servisu za generiranje
identifikatora narudžbi. Fix je dostupan tek u major verziji 11.x/12.x/13.x, što bi
zahtijevalo testiranje zbog mogućih breaking changeova u API-ju paketa. Rizik je
procijenjen kao nizak jer se paket koristi isključivo za generiranje slučajnih ID-jeva,
bez sigurnosno kritične funkcije (npr. kriptografskih ključeva). Preporuka: nadogradnja
u sljedećem redovnom ciklusu održavanja, s regresijskim testiranjem.

## Zaključak
Nakon hardeninga, sve tri produkcijske slike ne sadrže poznate HIGH ili CRITICAL
ranjivosti. Skeniranje je integrirano kao ponovljiv korak koji se može uključiti u
CI/CD pipeline pomoću "quality gate" naredbe:

\`\`\`
trivy image --severity CRITICAL,HIGH --exit-code 1 <naziv-slike>
\`\`\`

Ova naredba vraća exit kod 1 (fail) ako se pronađe HIGH ili CRITICAL ranjivost, čime
se sprječava objava kompromitirane slike u registar.