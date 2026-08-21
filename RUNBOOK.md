# Runbook — Troubleshooting Secure Event Ticketing Platform (Kubernetes)

## 1. Pad baze podataka (Postgres pod se ne diže / CrashLoopBackOff)

### Simptomi
- `kubectl get pods -n ticketing` pokazuje `postgres` pod u statusu `CrashLoopBackOff` ili `Error`
- `api`/`worker` podovi javljaju greške tipa "connection refused" na portu 5432

### Dijagnostika
\`\`\`
kubectl describe pod -n ticketing -l app=postgres
kubectl logs -n ticketing -l app=postgres --previous
\`\`\`

### Poznat scenarij (stvarno se dogodio tijekom razvoja)
Kod rolling updatea Deploymenta koji koristi PersistentVolumeClaim s `ReadWriteOnce`
pristupom, može doći do kratkog preklapanja starog i novog poda koji oba pokušavaju
montirati isti volumen. Postgres to detektira kroz nevažeći lock file
(`postmaster.pid`) i sam se čisto gasi, nakon čega se ispravno podiže novi pod.

**Log koji to potvrđuje:**
\`\`\`
could not open file "postmaster.pid": No such file or directory
performing immediate shutdown because data directory lock file is invalid
\`\`\`

### Rješenje
1. Provjeri je li se novi pod already digao ispravno: `kubectl get pods -n ticketing`
2. Ako je novi pod `1/1 Running`, incident je samoriješen — Postgres je ispravno
   detektirao konflikt i zaštitio integritet podataka umjesto da nastavi raditi
   u nekonzistentnom stanju.
3. Ako pod ostane u `CrashLoopBackOff`, provjeri PVC status:
   \`\`\`
   kubectl get pvc -n ticketing
   \`\`\`
   i po potrebi ručno obriši zaglavljeni stari pod:
   \`\`\`
   kubectl delete pod <ime-starog-poda> -n ticketing
   \`\`\`

### Prevencija
Za produkciju s više replika baze koristiti StatefulSet s `RollingUpdate` strategijom
i `podManagementPolicy: OrderedReady`, ili managed database servis izvan klastera.

---

## 2. Loš image tag (Deployment referencira sliku koja ne postoji)

### Simptomi
- Pod ostaje u statusu `ImagePullBackOff` ili `ErrImagePull`
- `kubectl get pods -n ticketing` pokazuje da se READY nikad ne popne na `1/1`

### Dijagnostika
\`\`\`
kubectl describe pod -n ticketing <ime-poda>
\`\`\`
U sekciji "Events" na dnu tražiti poruku poput:
\`\`\`
Failed to pull image "ticketing-api:v3": not found
\`\`\`

### Rješenje
1. Provjeri koje slike stvarno postoje u kind klasteru:
   \`\`\`
   docker exec -it ticketing-control-plane crictl images
   \`\`\`
2. Ako slika nedostaje, buildaj je i ponovno učitaj:
   \`\`\`
   docker build -t ticketing-api:<tag> ./api
   kind load docker-image ticketing-api:<tag> --name ticketing
   \`\`\`
3. Ako je problem u pogrešnom tagu u YAML-u, ispravi i ponovno primijeni:
   \`\`\`
   kubectl set image deployment/api api=ticketing-api:<ispravan-tag> -n ticketing
   \`\`\`
4. Ako je nova verzija općenito loša (ne samo krivi tag), koristi rollback:
   \`\`\`
   kubectl rollout undo deployment/api -n ticketing
   \`\`\`

### Prevencija
U CI/CD pipelineu tagirati slike SHA-om commita, ne s "latest" ili ručno pisanim
tagovima, da se izbjegnu typo greške.

---

## 3. Neispravan secret (pogrešna lozinka za bazu)

### Simptomi
- `api`/`worker` podovi su `Running`, ali `readinessProbe` na `/healthz` propada
  (`0/1` u READY koloni) ili aplikacija baca "password authentication failed" greške
- `kubectl logs <api-pod> -n ticketing` pokazuje PostgreSQL autentifikacijsku grešku

### Dijagnostika
\`\`\`
kubectl logs -n ticketing -l app=api --tail=50
kubectl get secret ticketing-secret -n ticketing -o jsonpath="{.data.POSTGRES_PASSWORD}"
\`\`\`
Zadnja naredba ispisuje base64 vrijednost — dekodiraj je da provjeriš je li točna:
\`\`\`
kubectl get secret ticketing-secret -n ticketing -o jsonpath="{.data.POSTGRES_PASSWORD}" | ForEach-Object { [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($_)) }
\`\`\`

### Rješenje
1. Enkodiraj ispravnu lozinku u base64:
   \`\`\`
   [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("ispravna-lozinka"))
   \`\`\`
2. Ažuriraj `k8s/secret.yaml` s ispravnom base64 vrijednosti
3. Primijeni izmjenu:
   \`\`\`
   kubectl apply -f k8s/secret.yaml
   \`\`\`
4. Restartaj podove koji koriste taj secret da povuku novu vrijednost
   (Kubernetes ne restarta automatski postojeće podove kod promjene Secreta):
   \`\`\`
   kubectl rollout restart deployment/api -n ticketing
   kubectl rollout restart deployment/worker -n ticketing
   kubectl rollout restart deployment/postgres -n ticketing
   \`\`\`

### Prevencija
Koristiti alat za upravljanje tajnama (npr. Sealed Secrets, External Secrets Operator,
ili HashiCorp Vault) umjesto ručnog base64 enkodiranja u produkciji — base64 nije
enkripcija i svatko s pristupom klasteru može pročitati Secret.

---

## 4. Rolling update / rollback — brzi podsjetnik naredbi

\`\`\`
# Pogledaj povijest revizija
kubectl rollout history deployment/api -n ticketing

# Promijeni sliku (rolling update)
kubectl set image deployment/api api=ticketing-api:<novi-tag> -n ticketing

# Prati status rolloutta
kubectl rollout status deployment/api -n ticketing

# Vrati na prethodnu verziju (rollback)
kubectl rollout undo deployment/api -n ticketing

# Vrati na specifičnu reviziju
kubectl rollout undo deployment/api --to-revision=<broj> -n ticketing
\`\`\`

---

## 5. Opći koraci za bilo koji "pod ne radi" problem

\`\`\`
kubectl get pods -n ticketing                          # brzi pregled statusa
kubectl describe pod <ime-poda> -n ticketing            # detalji + Events
kubectl logs <ime-poda> -n ticketing                    # trenutni logovi
kubectl logs <ime-poda> -n ticketing --previous          # logovi prije zadnjeg restarta
kubectl get events -n ticketing --sort-by='.lastTimestamp'  # svi eventi u namespaceu
\`\`\`