# coding_fano

Assistant IA polyvalent en français, orienté programmation, apprentissage et création.

## Stack
- Next.js 14 + TypeScript + Tailwind CSS
- Supabase Auth + PostgreSQL
- Groq API (modèle configurable, GPT-OSS-120B par défaut)
- Déploiement prévu sur Vercel

## Installation locale
1. Installer Node.js 20 ou plus récent.
2. Copier `.env.example` vers `.env.local`.
3. Renseigner les variables Supabase et Groq.
4. Lancer `npm install`, puis `npm run dev`.
5. Ouvrir http://localhost:3000.

## Variables nécessaires
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `SUPABASE_SECRET_KEY` (serveur uniquement, jamais dans le navigateur)
- `GROQ_API_KEY` (serveur uniquement)
- `GROQ_MODEL` (facultatif)

Ne jamais publier `.env.local`, une clé secrète Supabase, une clé Groq ou un token personnel.
Les fonctions d'intégration GitHub/Vercel et les paiements Premium seront ajoutés ensuite.
