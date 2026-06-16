# gestionnaireEnv — Vaultwarden self-hosted

Déploiement d'un gestionnaire de mots de passe personnel basé sur
[Vaultwarden](https://github.com/dani-garcia/vaultwarden) (réimplémentation
légère, compatible avec le protocole et les apps officielles Bitwarden),
prévu pour être déployé sur [Dockploy](https://dockploy.com/) à partir de ce
repo.

## Ce que contient ce repo

- `docker-compose.yml` — le service Vaultwarden, avec un volume persistant
  pour toutes les données (vault chiffré, config, pièces jointes).
- `.env.example` — modèle des variables à renseigner (jamais de secrets
  commités, voir `.gitignore`).

## Déployer sur Dockploy

1. **Pousser ce repo** sur un remote Git (GitHub/GitLab/...) accessible par
   ton instance Dockploy.
2. Dans Dockploy, créer une nouvelle application de type **Compose**, et la
   pointer vers ce repo (branche + `docker-compose.yml` à la racine).
3. Définir les variables d'environnement dans Dockploy (équivalent du
   `.env`) :
   - `DOMAIN` : laisse l'URL temporaire fournie par Dockploy pour l'instant,
     tu pourras la changer dès que tu as un domaine (étape 6).
   - `ADMIN_TOKEN` : génère une valeur forte en local avec
     `openssl rand -base64 48` et colle le résultat.
   - `SIGNUPS_ALLOWED=true` (pour pouvoir créer ton compte à l'étape 4).
4. **Déployer**. Une fois le conteneur up, ouvrir l'URL du service et créer
   ton compte (c'est ton vault personnel, choisis un mot de passe maître
   fort — c'est la seule clé qui protège tout le reste).
5. **Désactiver les inscriptions** : repasser `SIGNUPS_ALLOWED` à `false`
   dans Dockploy et redéployer, pour qu'aucun autre compte ne puisse être
   créé.
6. **Domaine définitif** (quand prêt) : configurer le sous-domaine dans
   Dockploy (ex: `vault.tondomaine.com`), pointer le DNS dessus, puis mettre
   à jour la variable `DOMAIN` avec l'URL complète en `https://` et
   redéployer.
7. **Installer le client** : extension navigateur ou app mobile "Bitwarden",
   dans les réglages choisir "self-hosted" et entrer ton URL de serveur.

## Sauvegardes

Toutes les données (la base de données chiffrée et les pièces jointes)
vivent dans le volume Docker `vw-data` (monté sur `/data` dans le
conteneur). C'est la **seule** copie de tes mots de passe : mets en place
une sauvegarde régulière de ce volume avant de t'en servir au quotidien.

## Accès admin

L'interface `/admin` (protégée par `ADMIN_TOKEN`) permet de voir les
comptes, forcer une déconnexion, désactiver des comptes, etc. Garde ce
token aussi confidentiel que ton mot de passe maître.
