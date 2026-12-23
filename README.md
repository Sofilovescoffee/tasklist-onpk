# Dokumentácia vypracovania zadania TaskList

## Semestrálna práca z predmetu ONPK, akademický rok 2026/2027

## Autorka: Bc. Sofia Mikulášová

---

## Úvod

Cieľom zadania je existujúcu aplikáciu TaskList kontajnerizovať, nasadiť do Kubernetes klastra a následne automatizovať jej build a nasadenie pomocou CI/CD.

Aplikácia pozostáva z troch komponentov:

| Komponent | Technológia | Port |
|---|---|---:|
| Frontend | Node.js + Express | 3000 |
| Backend | Node.js + Express | 8080 |
| Databáza | MongoDB 7 | 27017 |

```text
Prehliadač → Frontend → Backend → MongoDB
```

Frontend zabezpečuje používateľské rozhranie a preposiela API požiadavky backendu, ktorý následne komunikuje s databázou.

Dokumentácia je rozdelená na runbook, podľa ktorého je možné aplikáciu nasadiť a spustiť CI/CD, a popis vypracovania jednotlivých častí zadania.

---

# Časť I – Runbook

## 1. Požiadavky na prostredie

Na lokálne nasadenie aplikácie sú potrebné nasledujúce nástroje:

| Nástroj | Otestovaná verzia |
|---|---|
| Git | 2.53.0 |
| Podman | 5.7.0 |
| Minikube | 1.39.0 |
| Kubernetes | 1.35.11 |
| kubectl | 1.35.11 |
| Helm | 4.3.1 |

Pre Minikube klaster sú odporúčané 4 CPU a 8 GB RAM. Potrebné je internetové pripojenie.

**Nasadenie existujúcej aplikácie** využíva verejné images a nevyžaduje Docker Hub účet ani lokálnu inštaláciu Node.js.

**Spustenie CI/CD** navyše vyžaduje Docker Hub účet, repozitáre pre frontend a backend a Personal Access Token s oprávnením Read & Write. Inštalácia Tektonu je uvedená v časti 3; Kaniko sa spúšťa v kontajneri v rámci pipeline a nevyžaduje lokálnu inštaláciu.

## 2. Nasadenie aplikácie

### 2.1 Získanie repozitára

```bash
git clone https://github.com/Sofilovescoffee/tasklist-onpk.git
cd tasklist-onpk
```

Všetky ďalšie príkazy spúšťame z koreňového adresára repozitára.

### 2.2 Príprava Kubernetes klastra

```bash
MINIKUBE_ROOTLESS=true minikube start -p onpk-semestralka --driver=podman --container-runtime=containerd --cpus=4 --memory=8192 --kubernetes-version=v1.35.11
```

Ak už profil existuje, stačí ho spustiť:

```bash
minikube start -p onpk-semestralka
```

```bash
kubectl config use-context onpk-semestralka
kubectl get nodes
```

Node musí byť v stave `Ready`.

### 2.3 Nasadenie Helm chartov

Jednotlivé komponenty nasadíme do spoločného namespace `tasklist` v nasledujúcom poradí:

```bash
helm upgrade --install tasklist-mongodb ./charts/mongodb -n tasklist --create-namespace
helm upgrade --install tasklist-backend ./charts/backend -n tasklist
helm upgrade --install tasklist-frontend ./charts/frontend -n tasklist
```

MongoDB chart automaticky vytvorí Kubernetes Secret s prihlasovacími údajmi a connection stringom. Nie je potrebné ich vytvárať manuálne.

### 2.4 Overenie nasadenia

```bash
helm list -n tasklist
kubectl get deployments,pods,svc -n tasklist
```

Všetky tri Helm releases by mali byť v stave `deployed`. Po dokončení štartu musia byť pripravené všetky repliky.

Očakávaný výstup:

```text
NAME                READY   UP-TO-DATE   AVAILABLE
tasklist-backend    3/3     3            3
tasklist-frontend   2/2     2            2
tasklist-mongodb    1/1     1            1
```

```text
NAME                TYPE        PORT(S)
tasklist-backend    ClusterIP   8080/TCP
tasklist-frontend   NodePort    3000:30080/TCP
tasklist-mongodb    ClusterIP   27017/TCP
```

### 2.5 Sprístupnenie aplikácie

```bash
minikube service tasklist-frontend -n tasklist -p onpk-semestralka --url
```

Príklad výstupu:

```text
http://127.0.0.1:34059
```

**Frontend počúva v kontajneri na porte 3000 a jeho NodePort je 30080. Pri použití Podman drivera Minikube vytvára lokálny tunel s dynamicky prideleným portom. V prehliadači preto otvoríme adresu vrátenú príkazom, ktorá sa môže pri ďalšom spustení zmeniť.**

Ak tunel zostane bežať, terminál necháme otvorený.

V pätičke aplikácie pri prvom nasadení s predvolenou konfiguráciou očakávame stav:

```text
connected · web 1.0.0 · api 1.0.0
```

Funkčnosť overíme pridaním úlohy, jej označením za splnenú a následným odstránením. Opakovaným obnovením stránky môžeme sledovať aj identifikátor backendovej inštancie v pätičke.

**V tomto bode je aplikácia nasadená a funkčná.** Ďalšia časť je potrebná iba v prípade, že chceme pomocou CI/CD vytvoriť a nasadiť novú verziu.

## 3. Automatizovaný build a nasadenie pomocou CI/CD

### 3.1 Inštalácia Tektonu

V existujúcom Minikube klastri nainštalujeme Tekton Pipelines:

```bash
kubectl apply -f https://infra.tekton.dev/tekton-releases/pipeline/latest/release.yaml
kubectl get pods -n tekton-pipelines
```

Pred pokračovaním počkáme, kým budú pody Tektonu v stave `Running` a pripravené.

### 3.2 Prístup do Docker Hubu

Pipeline je nakonfigurovaná pre repozitáre `sofilovescoffee/tasklist-frontend` a `sofilovescoffee/tasklist-backend`.

Pri použití vlastného Docker Hub účtu vytvoríme dva verejné repozitáre `tasklist-frontend` a `tasklist-backend` a nahradíme používateľské meno `sofilovescoffee` v nasledujúcich súboroch:

| Súbor | Parameter |
|---|---|
| `tekton/task-build.yaml` | `--destination` |
| `charts/frontend/values.yaml` | `image.repository` |
| `charts/backend/values.yaml` | `image.repository` |

V Docker Hub nastaveniach vytvoríme Personal Access Token s oprávnením Read & Write. Token načítame do dočasnej premennej (pri vkladaní sa nezobrazuje):

```bash
read -rsp "Docker Hub token: " DOCKER_TOKEN; echo
```

Vytvoríme Secret a zmažeme dočasnú premennú:

```bash
kubectl create secret docker-registry dockerhub-credentials -n tasklist --docker-server=https://index.docker.io/v1/ --docker-username=sofilovescoffee --docker-password="$DOCKER_TOKEN"
unset DOCKER_TOKEN
```

Používateľské meno v príkaze musí zodpovedať použitému Docker Hub účtu.

### 3.3 Príprava zdrojových súborov

Vytvoríme archív obsahujúci zdrojový kód frontendu, backendu a Helm charty a sprístupníme ho pipeline prostredníctvom Kubernetes ConfigMap:

```bash
tar --exclude=node_modules --exclude=.git --exclude='.env*' -czf /tmp/tasklist-source.tar.gz frontend backend charts
kubectl create configmap tasklist-source -n tasklist --from-file=source.tar.gz=/tmp/tasklist-source.tar.gz
```

Pri neskoršej zmene zdrojových súborov alebo chartov vytvoríme archív rovnakým príkazom `tar` a aktualizujeme existujúcu ConfigMap:

```bash
kubectl create configmap tasklist-source -n tasklist --from-file=source.tar.gz=/tmp/tasklist-source.tar.gz --dry-run=client -o yaml | kubectl apply -f -
```

Prvá časť príkazu vytvorí YAML definíciu ConfigMap z aktuálneho archívu, druhá ju aplikuje na klaster.

### 3.4 Nasadenie konfigurácie pipeline

```bash
kubectl apply -f tekton/serviceaccount.yaml
kubectl apply -f tekton/rbac.yaml
kubectl apply -f tekton/task-build.yaml
kubectl apply -f tekton/task-deploy.yaml
kubectl apply -f tekton/pipeline.yaml
```

### 3.5 Spustenie pipeline

Pred spustením skontrolujeme aktuálnu verziu aplikácie v prehliadači. V súbore `tekton/pipelinerun.yaml` nastavíme parameter `version` na novú, zatiaľ nepoužitú verziu images, napríklad `1.0.3`.

```bash
kubectl create -f tekton/pipelinerun.yaml
```

Priebeh sledujeme pomocou:

```bash
kubectl get pipelineruns -n tasklist -w
```

Pipeline spúšťame iba raz a počkáme na jej dokončenie. Očakávaný stav je `Succeeded`. Sledovanie následne ukončíme pomocou Ctrl+C.

### 3.6 Overenie výsledku

```bash
kubectl get taskruns -n tasklist
kubectl get deployments -n tasklist -o wide
```

Všetky tri Tasks (build frontend, build backend a deploy) musia byť úspešne dokončené. Deploymenty musia využívať images s novým tagom.

Po obnovení stránky overíme, že sa v pätičke aplikácie zobrazila nová verzia frontendu aj backendu zodpovedajúca parametru `version`.

## 4. Ukončenie práce

Dočasné zastavenie klastra:

```bash
minikube stop -p onpk-semestralka
```

Úplné odstránenie klastra vrátane aplikácie a jej dát:

```bash
minikube delete -p onpk-semestralka
```

---

# Časť II – Vypracovanie zadania

## 1. Kontajnerizácia

Zadanie som vypracovávala lokálne na zariadení s operačným systémom Kubuntu 26.04.1 LTS. Na kontajnerizáciu som namiesto Dockeru použila Podman.

Pre frontend a backend som vytvorila samostatné Dockerfiles a ako base image som použila `node:22-alpine`. Chýbajúce súbory `package-lock.json` som vygenerovala pomocou dočasných Node.js kontajnerov, bez potreby lokálnej inštalácie Node.js.

```dockerfile
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
```

Zdrojový kód sa kopíruje až po inštalácii produkčných závislostí, čo umožňuje využitie build cache. Konfigurácia aplikácie je odovzdávaná prostredníctvom environment variables.

### Build a overenie images

Prvú verziu images som vytvorila manuálne pomocou Podmanu, aby som mohla overiť funkčnosť Dockerfiles pred implementáciou CI/CD.

```bash
podman build -t tasklist-frontend:1.0.0 ./frontend
podman build -t tasklist-backend:1.0.0 ./backend
```

Oba komponenty som testovala aj samostatne. Backend bez dostupnej databázy vrátil na endpointe `/api/info` nasledujúci výstup:

```json
{
  "version": "1.0.0",
  "instance": "c663c8d7aa7f",
  "databaseConnected": false
}
```

Frontend sa vykreslil aj bez dostupného backendu. Oba kontajnery bežia pod non-root používateľom `node`, čo som overila príkazom `id`:

```text
uid=1000(node) gid=1000(node) groups=1000(node)
```

### .dockerignore

Pre oba komponenty som vytvorila súbory `.dockerignore` a porovnala veľkosti images vytvorených s ich použitím a bez ich použitia.

| Image | S .dockerignore | Bez .dockerignore |
|---|---:|---:|
| Frontend | 177 MB | 177 MB |
| Backend | 186 MB | 186 MB |

Výsledná veľkosť sa nezmenila, pretože Dockerfiles kopírujú iba konkrétne potrebné súbory.

### Docker Hub

Images som označila sémantickou verziou 1.0.0 a publikovala pomocou `podman tag` a `podman push` do verejných repozitárov:

- [tasklist-frontend](https://hub.docker.com/r/sofilovescoffee/tasklist-frontend)
- [tasklist-backend](https://hub.docker.com/r/sofilovescoffee/tasklist-backend)

Ďalšie buildy a publikovanie images už zabezpečuje CI/CD pipeline.

## 2. Helm

Pre každý komponent som vytvorila samostatný Helm chart.

| Komponent | Repliky | Service | Úložisko |
|---|---:|---|---|
| Frontend | 2 | NodePort | – |
| Backend | 3 | ClusterIP | – |
| MongoDB | 1 | ClusterIP | emptyDir |

Každý chart obsahuje konfigurovateľné parametre, `values.schema.json`, Kubernetes labels, resource requests a limits, startup, liveness a readiness probes a výstup v `NOTES.txt`.

Charty som overila pomocou `helm lint`. Všetky tri prešli kontrolou s výsledkom `1 chart(s) linted, 0 chart(s) failed`.

Popis konfiguračných parametrov:

- [Frontend](charts/frontend/README.md)
- [Backend](charts/backend/README.md)
- [MongoDB](charts/mongodb/README.md)

### Prihlasovacie údaje MongoDB

Pri prvom nasadení chart automaticky vygeneruje prihlasovacie údaje a connection string a uloží ich do Secretu `tasklist-mongodb-secret`. Pri upgrade sa pomocou Helm funkcie `lookup` načítajú existujúce prihlasovacie údaje. Backend využíva hodnotu `MONGO_URL` z rovnakého Secretu.

MongoDB používa dočasné úložisko `emptyDir` pripojené na `/data/db`, takže pri odstránení podu dôjde k strate dát.

### Readiness probe backendu

V bonusovej časti zadania je uvedené, že backend má pripravené endpointy `/healthz` a `/readyz`. V dodanom `backend/server.js` sa však endpoint `/readyz` nenachádza.

Pre readiness probe som preto použila `/api/todos`, ktorý pred vytvorením spojenia s databázou vracia HTTP 503. Nevýhodou je vykonávanie databázového dotazu pri každej kontrole. Pre liveness probe som použila `/healthz`.

Toto riešenie nevyžaduje úpravu pôvodného aplikačného kódu.

## 3. CI/CD

Pre CI/CD som zvolila Tekton Pipelines (API v1), pretože umožňuje realizovať celý proces priamo v lokálnom Kubernetes klastri.

Build je realizovaný pomocou Kaniko (`v1.27.3-debug`), ktoré nevyžaduje Docker daemon. Nasadenie využíva Helm image vo verzii 4.3.0.

```text
              ┌── Build a push frontendu ──┐
Zdrojový kód ─┤                            ├── Helm deployment
              └── Build a push backendu ───┘
```

Frontend a backend využívajú spoločný build Task, ktorý je parametrizovaný názvom komponentu a verziou image. Oba buildy prebiehajú paralelne. Deployment sa spustí až po ich úspešnom dokončení.

| Súbor | Účel |
|---|---|
| `tekton/serviceaccount.yaml` | ServiceAccount pre build a Docker Hub autentifikáciu |
| `tekton/rbac.yaml` | ServiceAccount a oprávnenia deploymentu |
| `tekton/task-build.yaml` | Build a push image |
| `tekton/task-deploy.yaml` | Nasadenie aplikácie pomocou Helm |
| `tekton/pipeline.yaml` | Prepojenie jednotlivých Tasks |
| `tekton/pipelinerun.yaml` | Spustenie pipeline s konkrétnou verziou |

Prihlasovacie údaje do Docker Hubu sú uložené v Secret a priradené k ServiceAccount `tasklist-pipeline`. Deployment využíva samostatný ServiceAccount `tasklist-deployer` s RBAC oprávneniami obmedzenými na namespace `tasklist`.

Zdrojové súbory sú pipeline sprístupnené prostredníctvom archívu uloženého v ConfigMap, keďže som chcela riešenie otestovať ešte pred publikovaním zmien na GitHub. Pipeline je spúšťaná manuálne.

Deployment je realizovaný pomocou `helm upgrade --install`, pričom do chartov sa odovzdáva rovnaká hodnota pre tag image a premennú `APP_VERSION`. Pipeline pomocou `--wait --timeout 5m` čaká na pripravenosť komponentov.

### Overenie funkčnosti

Pred spustením pipeline bola v aplikácii nasadená verzia 1.0.0. Pri úspešnom testovaní som zmenila parameter verzie na 1.0.2 a overila stav jednotlivých Tasks:

```text
NAME                                  SUCCEEDED   REASON
tasklist-cicd-rmdrz-build-backend      True        Succeeded
tasklist-cicd-rmdrz-build-frontend     True        Succeeded
tasklist-cicd-rmdrz-deploy             True        Succeeded
```

Výstup po nasadení:

```text
NAME                READY   IMAGES
tasklist-backend    3/3     docker.io/sofilovescoffee/tasklist-backend:1.0.2
tasklist-frontend   2/2     docker.io/sofilovescoffee/tasklist-frontend:1.0.2
tasklist-mongodb    1/1     docker.io/library/mongo:7
```

Po obnovení stránky aplikácie sa zobrazila nová verzia:

```text
connected · web 1.0.2 · api 1.0.2 · tasklist-backend-867c775c85-bvmjw
```

Celý proces trval približne 64 sekúnd.

### Problémy pri vypracovaní

Pri vytváraní PipelineRun bolo potrebné nahradiť parameter `taskServiceAccountName` parametrom `serviceAccountName` vzhľadom na odlišnú syntax Tekton API v1.

Pri súbežnom spustení dvoch pipeline došlo ku konfliktu Helm operácií:

```text
UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress
```

Oba buildy prebehli úspešne, problém nastal až pri nasadení. Po ukončení duplicitnej pipeline a opätovnom spustení s novou verziou 1.0.2 prebehol celý CI/CD proces úspešne.

---

## Záver

Aplikáciu TaskList sa podarilo úspešne kontajnerizovať, nasadiť do lokálneho Kubernetes klastra a automatizovať jej build a nasadenie pomocou CI/CD.

Cloudová časť zadania využívajúca AWS a Terraform zatiaľ nie je implementovaná.
