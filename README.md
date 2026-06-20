<!-- README.md -->

## Infrastructure IA

Une stack IA entièrement auto-hébergée réunissant orchestrateur low-code, librairies d’agents et d’ingestion de données, base SQL + vectoriel, LLM locaux et serveur HTTPS, prête pour la production et clonable sur n’importe quel serveur.

### Ce qui est inclus (socle)
- ✅ **n8n self host** — orchestrateur d'automatisations IA métiers.
- ✅ **Librairies : agents, data** — Langchain, pydantic, llamaIndex, dagster, airbytes, Fast API.
- ✅ **Qdrant** — Vector store haute performance doté d’une API complète ; plus rapide que Postgres dans certains scénarios RAG
- ✅ **Markitdown** — Parsing de documents (PDF,PPTX,DOCX,Vidéo Youtube...) pour les LLM directement intégré sur n8n
- ✅ **Supabase** — Base de données as-a-service open source (PostgreSQL) offrant API instantanées, authentification et embeddings vecteur ; très utilisée par les agents IA
- ✅ **Ollama** — Outil multiplateforme pour installer et exécuter localement les derniers modèles LLM en une seule commande
- ✅ **Baserow** — Constructeur d’applications et base de données no-code open source ; alternative auto-hébergée à Airtable idéale pour stocker prompts et données structurées
- ✅ **Caddy** — Serveur web qui obtient et renouvelle automatiquement les certificats HTTPS/TLS pour vos domaines personnalisés

## Sommaire

1. [Pré-requis](#pré-requis)
2. [Installation rapide](#installation-rapide)
3. [Étape 1 – Cloner le dépôt](#étape-1--cloner-le-dépôt)
4. [Étape 2 – Ouvrir les ports 80 / 443](#étape-2--ouvrir-les-ports-80443)
5. [Étape 3 – Créer et remplir `.env`](#étape-3--créer-et-remplir-env)
6. [Configuration Caddy / Production](#configuration-caddy--production)
7. [Étape 4 – Démarrer les services](#étape-4--démarrer-les-services)
8. [Mises à jour](#mises-à-jour)

---

## Pré-requis

| Outil                   | Version ≥ | Pourquoi                        |
| ----------------------- | --------- | ------------------------------- |
| Git                     | 2.35      | Cloner / mettre à jour le dépôt |
| Docker & Docker Compose | 24        | Lancer les conteneurs           |
| Python                  | 3.10      | Exécuter `start_services.py`    |
| UFW (Ubuntu)            | activé    | Pare-feu simplifié              |

---

## Installation rapide

```bash
git clone https://github.com/Architecte-IA-Academie/infra-ia-local.git
cd mon-infra-ia
cp .env.example .env   # puis éditez .env
sudo ufw allow 80 && sudo ufw allow 443
sudo ufw reload
python3 start_services.py --profile cpu
```

## Étape 1 – Cloner le dépôt

```bash
git clone https://github.com/Architecte-IA-Academie/infra-ia-local.git
cd infra-ia-local
```

## Étape 2 – Ouvrir les ports pour Caddy

```bash
sudo ufw enable
sudo ufw allow 80  # ouvre 80 et 443 TCP
sudo ufw allow 443
sudo ufw reload
```

Vérifiez ensuite sudo ufw status.

## Étape 3 – Créer et remplir .env

Copier le modèle :

```bash
cp .env.example .env
```

Renseigner toutes les variables marquées [required] :

Avant de lancer les services, tu as besoin de créer vos variables d'environnement pour Supabase en suivant leurs guides. Lisez [le guide officiel de Supabase](https://supabase.com/docs/guides/self-hosting/docker).

```dotenv
########################
# Qdrant
########################
QDRANT__SERVICE__API_KEY=ta-cle-api-qdrant

########################
# n8n
########################
N8N_ENCRYPTION_KEY=super-secret-key
N8N_USER_MANAGEMENT_JWT_SECRET=n8n-super-secret-key

########################
# Supabase
########################
POSTGRES_PASSWORD=your-super-secret-and-long-postgres-password
JWT_SECRET=your-super-secret-jwt-token-with-at-least-32-characters-long
ANON_KEY=...
SERVICE_ROLE_KEY=...
DASHBOARD_USERNAME=supabase
DASHBOARD_PASSWORD=this_password_is_insecure_and_should_be_updated
POOLER_TENANT_ID=your-tenant-id
```

## Configuration Caddy / Production

> [!IMPORTANT]
> Générez toujours des valeurs **aléatoires et sécurisées** pour chacun des secrets.
> Ne réutilisez **jamais** les exemples fournis en production.

## Variables d’environnement de production (optionnel)

Décommentez uniquement si vous exposez les services en HTTPS ; sinon, laissez-les commentés :

```dotenv
############
# Caddy – Configuration
############

N8N_HOSTNAME=n8n.votredomaine.com
SUPABASE_HOSTNAME=supabase.votredomaine.com
BASEROW_HOSTNAME=baserow.votredomaine.com
OLLAMA_HOSTNAME=ollama.votredomaine.com
LETSENCRYPT_EMAIL=adresse@votredomaine.com
```

## Étape 4 – Démarrer les services

Le dépôt contient un script start_services.py qui démarre Supabase et les services IA locaux.
Utilisez le paramètre --profile pour choisir la configuration GPU :

### Utilisateurs de GPU Nvidia

```bash
python start_services.py --profile gpu-nvidia
```

[!NOTE] Première utilisation de votre GPU ? Suivez d’abord la documentation Ollama Docker pour activer l’accès GPU.

### Utilisateurs de GPU AMD (sous Linux)

```bash
python start_services.py --profile gpu-amd
```
### Autres cas (CPU)

```bash
python start_services.py --profile cpu
```

Le script :

Télécharge les images Docker manquantes.

Compose tous les services (Supabase, n8n, Qdrant, Ollama, Baserow, Caddy).

Affiche les URLs :

n8n : http://localhost:5678
Supabase Studio : http://localhost:8000

## Configuration Caddy / Production

Créez les enregistrements DNS pour chaque sous-domaine (n8n., supabase., …).

Décommentez puis ajustez les variables \*\_HOSTNAME et LETSENCRYPT_EMAIL dans .env.

Caddy activera alors automatiquement HTTPS (certificats Let’s Encrypt).

## Mises à jour

```bash
docker compose down
docker compose pull
python3 start_services.py --profile cpu
```

## Licence

Ce projet est distribué sous la licence Apache 2.0.
