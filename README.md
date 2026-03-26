# 🛍️ GudShop Manager v3.0

**Système intégré de gestion commerciale pour proxy buying RD → Haïti**

33 pages • 14 modules • 4 rôles • Mobile-first PWA

---

## 🚀 Déploiement rapide

### 1. Créer le projet Supabase
1. Aller sur [supabase.com](https://supabase.com) → **New Project**
2. Région : **São Paulo** (meilleure latence pour les Caraïbes)
3. Noter le mot de passe de la base de données

### 2. Exécuter le schema SQL
1. Dashboard Supabase → **SQL Editor**
2. Copier-coller le contenu de `supabase/schema.sql`
3. Cliquer **Run**

### 3. Configurer l'authentification
1. Dashboard → **Authentication** → **Settings**
2. Activer **Email** dans les providers
3. Désactiver "Confirm email" pour simplifier (optionnel)

### 4. Variables d'environnement
```bash
cp .env.example .env.local
```
Remplir avec les clés de **Dashboard → Settings → API** :
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### 5. Lancer en local
```bash
npm install
npm run dev
```
→ Ouvrir [http://localhost:3000](http://localhost:3000)

### 6. Déployer sur Vercel
1. Push sur GitHub
2. [vercel.com](https://vercel.com) → **Import Project** → sélectionner le repo
3. Ajouter les variables d'environnement (NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY)
4. **Deploy** ✅

---

## 📋 Modules

| Module | Description |
|--------|-------------|
| Dashboard | 8 KPIs, alertes, graphiques par statut/plateforme |
| Commandes | Multi-articles, 8 statuts, calcul automatique des coûts |
| Clients | B2B/B2C, zones de livraison, solde automatique |
| Paiements | MonCash, Multiconnect, espèces, virement |
| Catalogue | Produits avec photos, catégories, marges |
| Fournisseurs | En ligne + locaux RD, score fiabilité |
| Groupage | Lots d'expédition, répartition coûts au prorata |
| Stock | Mouvements, alertes, barres visuelles |
| Veille | Prix concurrents, alertes, tendances |
| Comptabilité | Coûts réels vs estimés, variance, recommandations |
| Factures | Reçus PDF, partage WhatsApp |
| WhatsApp | Messages auto en créole par statut |
| Retours | Remboursements, suivi, impact comptable |
| Équipe | 4 rôles, permissions, invitations par code |

## 🔐 Authentification

- **Premier inscrit = Administrateur** (automatique)
- Les suivants ont besoin d'un **code d'invitation** (format `GS-XXXXXX`)
- L'admin génère les codes depuis **Équipe → 🔗 Inviter**
- 4 rôles : Admin, Opérations, Support, Comptabilité

## 🛠️ Stack

- **Frontend** : Next.js + React + Tailwind CSS
- **Backend** : Supabase (PostgreSQL + Auth + RLS + Storage)
- **Hébergement** : Vercel (gratuit)
- **Mobile** : PWA installable

---

*GudShop Manager — Système réplicable pour proxy buying*
