# DEPLOYMENT — Vercel serverless + Neon (plan B : Railway)

Chaîne complète : **Front React + API Django dans UN SEUL projet Vercel
(mode services, même origine)** → **PostgreSQL Neon** + **stockage objet
privé Cloudflare R2** + **microservice OCR (FastAPI + PaddleOCR, hors
Vercel)**.

## 1. Architecture et contraintes serverless respectées

| Contrainte Vercel | Réponse DocuWare |
|---|---|
| Filesystem éphémère | Stockage objet **S3 obligatoire en prod** (`STOCKAGE_MODE=s3`) ; aucune écriture locale. |
| Pas de processus persistant | Crons via **Vercel Cron** → `GET /cron/purge-rejets` et `GET /cron/relance-moderateurs` (Bearer CRON_SECRET). |
| Limite de taille du corps | Plateau **18 Mo** (B2) + **mode bêta corps étendu activé** (variable `VERCEL_BODY_SIZE_LIMIT`, runtime Python, mémoire 4 Go). |
| PaddleOCR impossible sur Vercel | Microservice OCR **séparé** ; le backend n'a aucune dépendance PaddleOCR (RB16). |
| Fichiers statiques admin | **whitenoise** ; `collectstatic` lancé automatiquement par le preset Django (STATIC_ROOT configuré). |
| Cold starts / fonction courte | Logique métier sans process long ; les emails sont envoyés de façon best-effort (échec journalisé sans casser l'opération). |

## 2. Étapes de déploiement Vercel

### 2.1 Neon (base PostgreSQL)
1. Créer le projet Neon ; branches recommandées : **development** et
   **production** (branches Neon).
2. Copier la connection string de production avec `sslmode=require`
   (variante **-pooler** recommandée pour l'application).

### 2.2 Cloudflare R2 (stockage privé)
1. Créer un bucket **privé** (ex. `docuware-prive`) — jamais public (D4).
2. Créer un **token API** (access key / secret key) limité à ce bucket.
3. Renseigner `STORAGE_ENDPOINT_URL` (ex.
   `https://<compte>.r2.cloudflarestorage.com`), `STORAGE_ACCESS_KEY_ID`,
   `STORAGE_SECRET_ACCESS_KEY`, `STORAGE_BUCKET_NAME`,
   `STORAGE_REGION_NAME=auto`, `STORAGE_ADDRESSING_STYLE=path`.
4. Autoriser l'origine du front à lire les URL signées : R2 expose
   `Content-Disposition` via CORS (`cors.json` du bucket : origins du front +
   `http://localhost:5173`, methods GET, expose `Content-Disposition`).

### 2.3 Microservice OCR (RB16/B4)
À héberger **hors Vercel** (Fly.io, Railway, OVH…). Le backend appelle :

| Route | Description |
|---|---|
| `POST {OCR_SERVICE_URL}/v1/jobs` | multipart `fichier=<pdf>` + en-tête `X-OCR-KEY: <OCR_SERVICE_KEY>` → `201 {"id_job": "…"}` |
| `GET {OCR_SERVICE_URL}/v1/jobs/{id_job}` | → `200 {"statut": "EN_COURS\|TERMINE\|ECHEC", "texte": "…", "titre_suggere": "…", "type_suggere_code": "COURS"}` |

Le client est `apps/scan/client.py` (requests, timeout configurable). Le
service lance PaddleOCR sur le PDF (1 à 20 pages, une page par photo — P3).
Tant que `OCR_SERVICE_URL` est vide, les scans restent fonctionnels : le
dépôt est créé et le job passe `ECHEC` **sans casser le dépôt**.

### 2.4 Projet Vercel (mono-projet, mode services)
1. Importer le dépôt **sans choisir de Root Directory** : le
   `vercel.json` à la racine définit les deux services — `backend`
   (`root: backend`, framework `django`) et `frontend` (`root: frontend`,
   framework `vite`). Le preset Django détecte `manage.py`, l'entrypoint
   via `WSGI_APPLICATION = config.wsgi.application`, installe
   `requirements.txt` et lance `collectstatic` automatiquement.
2. Routage public (rewrites racine, ordre significatif) :
   `/api/(.*)`, `/admin/(.*)` (admin Django — P5) et `/media-prive/(.*)`
   → service `backend`, puis `/(.*)` → service `frontend` (SPA). Le
   service reçoit le chemin d'origine : le backend voit `/api/v1/…`,
   **aucune adaptation d'URL dans le code**.
3. Services internes : **aucun binding** — le front est statique et
   appelle l'API en même origine (`/api/v1`, défaut du build via
   `frontend/.env.production`) ; le backend n'appelle aucun service du
   projet (e-mails vers `URL_FRONT`, OCR externe via `OCR_SERVICE_URL`).
4. Crons **au niveau projet** (clé `crons` du vercel.json racine) : les
   GET planifiés suivent la table de routage et atteignent le backend
   via `/api/v1/cron/…`, avec `Authorization: Bearer CRON_SECRET`
   (envoyer la variable `CRON_SECRET` sur le projet).
5. **Extended Body Size (beta) activé**, mémoire 4 Go
   (requis pour les dépôts 18 Mo — B2).
6. Variables d'environnement du projet Vercel (jamais dans le dépôt) :
   `DJANGO_ENV=prod`, `DJANGO_SETTINGS_MODULE=config.settings.prod`,
   `SECRET_KEY`, `DATABASE_URL`, `ALLOWED_HOSTS` (le domaine de déploiement),
   `CSRF_TRUSTED_ORIGINS` (le même domaine — indispensable au login
   `/admin`), `STOCKAGE_MODE=s3`, `STORAGE_*`, `EMAIL_*`,
   `EMAIL_DOMAINS`, `MATRICULE_REGLES` (optionnel), `URL_FRONT`
   (le domaine du site, ex. `https://<domaine>`), `URL_API_LOCALE`,
   `CRON_SECRET`, `OCR_SERVICE_URL`, `OCR_SERVICE_KEY`.
   Côté front : `VITE_USE_MOCKS=false` et `VITE_API_URL=/api/v1` sont
   déjà fixés par `frontend/.env.production` (surchargables ici si besoin).
   `CORS_ALLOWED_ORIGINS` devient facultatif : l'appel est même-origine
   (le conserver si un autre domaine front est ajouté un jour).

### 2.5 Migrations et premier démarrage
Les migrations ne s'exécutent pas automatiquement sur Vercel. Deux options
documentées :
- **Recommandée** : les exécuter depuis la CI ou une workstation connectée :
  `DATABASE_URL="<neon-prod>" python manage.py migrate` ;
- ou un **job de migration** séparé (GitHub Action) déclenché avant le déploiement.

Puis : `python manage.py collectstatic --noinput` (si statiques), créer le
**premier administrateur** hors API :
`DATABASE_URL=… python manage.py createsuperuser`, et NE PAS exécuter
`seed_demo --avec-comptes` en production (référentiel seul si besoin :
`python manage.py seed_demo` sans comptes).

### 2.6 Vérifications post-déploiement
- `GET https://<domaine>/api/v1/sante` → `api/base/stockage: ok`.
- Connexion front → JWT → dépôt d'un PDF 17 Mo → circuit de validation.
- Cron : appeler manuellement les deux endpoints avec le secret puis
  vérifier `GET /journal`.

## 3. Plan B — Railway (procédure complète)

Railway héberge un **processus persistant** : pas de limite de corps 4,5 Mo,
filesystem non persistant (stockage S3 toujours requis) et cron natif.

1. **Service** : *New Project → Deploy from GitHub repo*, Root Directory
   `backend/` ; Railway détecte Python — builder via
   `pip install -r requirements.txt`.
2. **Commande de démarrage** (Procfile ou start command) :

   ```bash
   gunicorn config.wsgi:application --workers 2 --threads 4 --timeout 120 --bind 0.0.0.0:$PORT
   ```

3. **Variables** : identiques à Vercel (`DJANGO_ENV=prod`,
   `DJANGO_SETTINGS_MODULE=config.settings.prod`, `DATABASE_URL`, `SECRET_KEY`,
   `STORAGE_*`…). Railway fournit un domaine public : mettre à jour
   `ALLOWED_HOSTS` et `URL_API_LOCALE`/`URL_FRONT` selon l'URL.
4. **Base** : utiliser Neon (recommandé, identique au plan A) ou le plugin
   PostgreSQL Railway (la variable `DATABASE_URL` est alors injectée
   automatiquement — ajouter `?sslmode=require`).
5. **Migrations** : Railway déployant à chaque push, ajouter à la commande de
   démarrage : `python manage.py migrate --noinput && gunicorn …`.
6. **Cron interne** : Railway Cron (onglet *Variables → Cron* ou service
   *Railway Cron*) exécute quotidiennement :

   ```bash
   curl -fsS -H "Authorization: Bearer $CRON_SECRET" https://<backend>.up.railway.app/api/v1/cron/purge-rejets
   curl -fsS -H "Authorization: Bearer $CRON_SECRET" https://<backend>.up.railway.app/api/v1/cron/relance-moderateurs
   ```

7. **Statiques** : `python manage.py collectstatic --noinput` au démarrage
   (whitenoise), ou CDN.

### Comparaison Vercel ↔ Railway

| Critère | Vercel serverless | Railway (conteneur) |
|---|---|---|
| Coût au repos | quasi nul | facturé à l'heure |
| Corps de requête | bêta étendu (18 Mo OK, marge B2) | sans limite pratique |
| Crons | Vercel Cron (vérifier la fréquence autorisée par le plan) | Railway Cron libre |
| Cold starts | oui (latence première requête) | non |
| Scalabilité pics | automatique | manual/horizontal |
| Complexité ops | faible | moyenne (workers, health checks) |

## 4. Correspondance des variables d'environnement

Voir `.env.example` ( Exhaustif, sans valeurs réelles) : `SECRET_KEY`,
`DATABASE_URL`, `EMAIL_*`, `CORS_ALLOWED_ORIGINS`, `STORAGE_*` (R2/MinIO),
`OCR_SERVICE_URL`/`OCR_SERVICE_KEY`, `CRON_SECRET`, `EMAIL_DOMAINS`,
`MATRICULE_REGLES`, `URL_FRONT`, `URL_API_LOCALE`, `ALLOWED_HOSTS`,
`FICHIER_TAILLE_MAX_MO`, `URL_SIGNEE_SECONDES`.

## 5. Points d'attention

- **Le front appelle `VITE_API_URL`** → `/api/v1` en même origine
  (défaut du build de production via `frontend/.env.production`) ;
  en développement local, `http://localhost:8000/api/v1` ou le proxy
  Vite (`/api` → `http://localhost:8000`).
- Les liens dans les emails et notifications pointent vers **la page front**
  (`URL_FRONT` + `/documents/{id}`), jamais vers l'API ni vers le stockage.
- Les URL signées expirent après **5 minutes** (B3) : renvoyer
  `GET /versions/{id}/telechargement` si besoin d'un nouveau lien.
- Sur Vercel, vérifier la **fréquence de cron autorisée** par le plan
  (contrat B1) — la fréquence quotidienne des `vercel.json` est le minimum
  viable ; la purge reste contrôlée à la requête (délais métier 48 h).
