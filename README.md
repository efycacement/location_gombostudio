# location.gombo.studio

Site de **location de matériel vidéo & photo de Gombo Studio** (grille tarifaire à la journée, en francs CFA).
Application React (générée avec Lovable : Vite + TanStack), hébergée sur **Hostinger**.

🌐 Production : https://location.gombo.studio/

---

## Pourquoi ce dépôt
Garder **chaque version** du site avant de la redéployer sur Hostinger :
- on peut voir ce qui a changé entre deux versions ;
- on peut **revenir en arrière** en quelques minutes si une mise en ligne pose problème.

## Organisation

| Élément | Rôle |
|---|---|
| `src/`, `public/`, `package.json`… | Code source du site (à importer depuis Lovable, voir ci‑dessous) |
| `hostinger/.htaccess` | Règles Apache pour Hostinger (HTTPS, routes React, cache) |
| `.github/workflows/deploy-hostinger.yml` | Construit le site et l'envoie sur Hostinger par FTP |
| `archives/` | Instantanés de référence du site en ligne |
| `CHANGELOG.md` | Journal des versions publiées |

## Étape 1 — Importer le code source (une seule fois)
Le code se trouve dans le projet **Lovable**. Deux options :

1. **Recommandé : synchro GitHub de Lovable** — dans Lovable : *Settings → GitHub → Connect*. Lovable crée son propre dépôt et y pousse chaque modification automatiquement. On fusionne ensuite son contenu ici (ou on utilise directement ce dépôt Lovable avec les fichiers de cette branche).
2. **Téléchargement** — exporter le projet Lovable en ZIP, le décompresser à la racine de ce dépôt (sans `node_modules/` ni `dist/`), puis commiter.

## Étape 2 — Configurer le déploiement (une seule fois)
Dans GitHub : *Settings → Secrets and variables → Actions → New repository secret* :

| Secret | Où le trouver (hPanel Hostinger → Fichiers → Comptes FTP) |
|---|---|
| `HOSTINGER_FTP_SERVER` | Hôte FTP (ex. `ftp.gombo.studio` ou l'IP) |
| `HOSTINGER_FTP_USERNAME` | Identifiant FTP |
| `HOSTINGER_FTP_PASSWORD` | Mot de passe FTP |
| `HOSTINGER_FTP_DIR` | Dossier du sous-domaine, terminé par `/` (ex. `/domains/gombo.studio/public_html/location/`) |

> ⚠️ Ne jamais écrire ces identifiants dans un fichier du dépôt.

## Étape 3 — Publier une nouvelle version
1. Modifier le site (dans Lovable ou en local) et commiter.
2. Ajouter une ligne dans `CHANGELOG.md`.
3. Créer l'étiquette de version et la pousser :
   ```bash
   git tag -a v1.1.0 -m "Nouveaux tarifs décembre"
   git push origin v1.1.0
   ```
4. GitHub construit le site et le met en ligne sur Hostinger (onglet **Actions** pour suivre).

Numérotation : `vMAJEUR.MINEUR.CORRECTIF` — ex. `v1.0.1` correction de prix, `v1.1.0` nouvelle section, `v2.0.0` refonte.

## Revenir à une version précédente
Onglet **Actions** → *Déployer sur Hostinger* → *Run workflow* → choisir l'étiquette (ex. `v1.0.0`) dans la liste.

## Travailler en local
```bash
npm install
npm run dev      # aperçu local
npm run build    # génère le dossier dist/ à envoyer sur Hostinger
```
