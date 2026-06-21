# Ashvex — Site officiel

Site connecté à une vraie base de données partagée (Supabase) : tous les visiteurs
voient les mêmes produits, peu importe leur appareil.

## ÉTAPE 1 — Configurer la base de données (à faire une seule fois)

1. Va sur ton projet Supabase (supabase.com)
2. Dans le menu de gauche, clique sur **SQL Editor**
3. Clique sur **New query**
4. Ouvre le fichier `setup.sql` de ce dossier, copie tout son contenu
5. Colle-le dans l'éditeur Supabase
6. Clique sur **Run** (ou le bouton ▶️)
7. Tu dois voir un message de succès — c'est fait, la base est prête

## ÉTAPE 2 — Mettre le code sur GitHub

1. Va sur github.com → **New repository**
2. Nom : `ashvex-site` → **Create repository**
3. Clique sur **uploading an existing file**
4. Glisse-dépose TOUS les fichiers et dossiers de ce projet (sauf `node_modules` s'il existe)
5. Clique **Commit changes**

## ÉTAPE 3 — Déployer sur Vercel

1. Sur vercel.com → **Add New Project**
2. Importe le dépôt `ashvex-site`
3. Laisse les réglages par défaut (Vercel détecte Vite automatiquement)
4. Clique **Deploy**
5. Attends 1-2 minutes → ton site est en ligne sur une URL `.vercel.app`

## ÉTAPE 4 — Connecter ashvex.online

1. Dans Vercel → ton projet → **Settings** → **Domains**
2. Ajoute `ashvex.online`
3. Vercel te donne des instructions DNS (des lignes à copier)
4. Va sur Namecheap → ton domaine → **Advanced DNS**
5. Ajoute les enregistrements exactement comme indiqué par Vercel
6. Attends entre 10 minutes et quelques heures (propagation DNS)

## Accès admin (gestion des produits)

- URL : `https://ashvex.online/#/valmond-nawens-40712070-hgvxy-outeygd`
- Mot de passe : `Valmond12+`

⚠️ Cette URL n'est pas visible publiquement sur le site, mais elle n'est pas non
plus un vrai secret cryptographique — ne la partage avec personne d'autre que toi.

## Développement local (optionnel, pour tester avant de publier)

```
npm install
npm run dev
```
