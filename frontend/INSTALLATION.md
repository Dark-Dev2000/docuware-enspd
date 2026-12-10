# INSTALLATION — Front-end DocuWare (ENSPD)

Guide pas à pas pour un **débutant** : extraire le livrable, installer les
outils, lancer l'application en **mode démonstration** (sans back-end) puis la
connecter à l'**API réelle**.

---

## 1. Ce qu'il vous faut avant de commencer

| Outil | Version | Vérifier avec |
|---|---|---|
| Node.js | **20 ou plus** (22 recommandé) | `node -v` |
| npm | **10 ou plus** (inclus avec Node) | `npm -v` |
| VS Code (ou autre éditeur) | dernière | — |
| Un navigateur moderne | Chrome / Edge / Firefox | — |

> Node.js se télécharge sur <https://nodejs.org> (choisir la version « LTS »).

---

## 2. Extraire le livrable

1. Récupérer le fichier `GED-ENSPD-FRONTEND.zip`.
2. **Clic droit → Extraire tout** (Windows) ou double-clic (macOS) ou
   `unzip GED-ENSPD-FRONTEND.zip` (Linux).
3. Ouvrir le dossier `GED-ENSPD-FRONTEND` dans **VS Code**
   (Fichier → Ouvrir le dossier).

---

## 3. Ouvrir deux terminaux dans VS Code

Menu **Terminal → Nouveau terminal**. Deux terminaux sont utiles :

- **Terminal 1** : commandes npm (installation, build, tests) ;
- **Terminal 2** : serveur de développement.

---

## 4. Installer les dépendances (Terminal 1)

```bash
npm install
```

Cette étape télécharge les bibliothèques (React, Vite, Tailwind…) dans le
dossier `node_modules`. Elle prend 1 à 3 minutes selon la connexion.

---

## 5. Configurer l'environnement

À la racine du projet, **copier** le fichier `.env.example` en `.env` :

```powershell
# Windows (PowerShell ou CMD)
copy .env.example .env
```

```bash
# Linux / macOS
cp .env.example .env
```

> **IMPORTANT — Windows** : ne tapez JAMAIS de lignes du type
> `VITE_API_URL=http://...` directement dans le terminal (message
> « n'est pas reconnu comme nom d'applet de commande… »). Ces lignes
> s'écrivent uniquement **dans le fichier `.env`**, ouvert dans VS Code.
> Après chaque modification de `.env`, **redémarrez le serveur**
> (Ctrl+C dans le terminal 2, puis `npm run dev`) : Vite ne recharge
> pas toujours les variables d'environnement à chaud.

Le mode par défaut est déjà le bon : ouvrez `.env`, vous devez avoir
exactement ces deux lignes :

### Mode A — Démonstration (aucun back-end nécessaire) — PAR DÉFAUT

```ini
VITE_API_URL=http://localhost:8000/api/v1
VITE_USE_MOCKS=true
```

L'application démarre avec des **données de démonstration** (mocks MSW)
reproduisant fidèlement le contrat API v1.2.0 : comptes de test, documents
ENSPD, notifications, bannette de validation… Les écrans et les parcours sont
identiques à ceux de la production.

> Le mode démo est **actif par défaut** : même sans fichier `.env`,
> l'application démarre en démonstration. Passer en API réelle exige
> alors explicitement `VITE_USE_MOCKS=false`.

**Comptes de démonstration** (mot de passe commun : `DocuWare2026!`) :

| Rôle | Identifiant |
|---|---|
| Étudiant | `24G00333` |
| Enseignant | `0987654` |
| Modérateur | `0977231` |
| Administrateur | `0955432` |

> Le rôle est **déduit du matricule** (jamais choisi à l'inscription) —
> conformément à la décision D19 du contrat.

### Mode B — API réelle (back-end Django démarré)

```ini
VITE_API_URL=http://localhost:8000/api/v1
VITE_USE_MOCKS=false
```

En production (Vercel, **mono-projet mode services**) : front et API sont
servis depuis le même domaine — le `vercel.json` racine route `/api/(.*)`
vers le service backend. Le build de production lit automatiquement
`.env.production` (versionné) : `VITE_API_URL=/api/v1` (chemin relatif,
sans CORS) et `VITE_USE_MOCKS=false`. Pour une prévisualisation locale du
build de production avec l'application de démonstration, créer un
`.env.production.local` (ignoré par Git) avec `VITE_USE_MOCKS=true`.

---

## 6. Démarrer l'application (Terminal 2)

```bash
npm run dev
```

Ouvrir l'adresse affichée : **<http://localhost:5173>**.

- La page d'accueil publique présente la plateforme.
- **Se connecter** avec un compte de démonstration (mode A).
- L'interface s'adapte au rôle du compte connecté.

---

## 7. Vérifier le bon fonctionnement

```bash
npm run build      # construit la production dans dist/
npm run apercu     # sert le build (http://localhost:4173)
npm test           # suite de tests Vitest + RTL (36 tests)
```

Critères attendus :

- `npm run build` se termine sans erreur et affiche le bloc `PWA v…`
  (manifeste + service worker générés) ;
- `npm test` affiche **36 tests passés** (4 fichiers) ;
- dans le navigateur : connexion étudiant → accueil avec actions rapides ;
  exploration par département → filière → promotion → module ; fiche document
  avec aperçu PDF ; bascule **thème clair/sombre** et **langue FR/EN** depuis
  les paramètres (ou les boutons de la barre supérieure).

---

## 8. Problèmes fréquents

| Symptôme | Cause probable | Solution |
|---|---|---|
| `npm install` échoue | Node trop ancien | installer Node 20+ puis relancer |
| Page blanche après `npm run dev` | `.env` absent | recopier `.env.example` en `.env` |
| Erreur esbuild `No matching export ... for import "default"` | version obsolète du livrable | utiliser le zip corrigé (bogue corrigé dans `Document.jsx`) |
| `AggregateError [ECONNREFUSED]` / `[vite] http proxy error: /api/v1/...` | les mocks sont désactivés (`VITE_USE_MOCKS=false`) et aucun back-end ne tourne sur le port 8000 | mettre `VITE_USE_MOCKS=true` dans `.env`, **redémarrer** `npm run dev` — ou démarrer le back Django |
| `VITE_API_URL=...` « n'est pas reconnu comme nom d'applet de commande » | variables tapées directement dans PowerShell | NE RIEN taper : écrire ces lignes dans le fichier `.env` puis redémarrer le serveur |
| « Le serveur DocuWare est injoignable » | `VITE_USE_MOCKS=false` sans back | passer le mode A (`true`) ou démarrer le back Django |
| Aperçu PDF bloqué en mode démonstration | service worker de l'ancien build | vider le cache du site (F12 → Application → Clear storage) |
| Port 5173 occupé | autre instance dev | `npm run dev -- --port 5174` |

---

## 9. Déploiement (rappel)

Le front est une application **statique** : `npm run build` produit `dist/`.
Sur **Vercel**, il est déployé comme service `frontend` du **même projet**
que le backend (voir `vercel.json` racine et
[`backend/DEPLOYMENT.md`](../backend/DEPLOYMENT.md) § 2.4) : cadre « Vite »,
build `npm run build`, sortie `dist`. Le build de production fixe
`VITE_API_URL=/api/v1` et `VITE_USE_MOCKS=false` via `.env.production`
(overridables en variables de projet Vercel si besoin).
Aucun secret côté front : ces deux variables sont **publiques** par nature.
