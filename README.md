# Automatisation de Déploiement avec Ansible

Ce playbook **Ansible** provisionne et déploie automatiquement une architecture web 3-tiers conteneurisée (`Nginx` + `Python Flask` + `PostgreSQL`) sécurisée en HTTPS sur un serveur Linux Ubuntu distant.

## Ce que le playbook automatise
1. Installation de `Docker`, `Docker Compose`, `Git`, `UFW` et `OpenSSL`.
2. Configuration et activation du pare-feu **UFW** (ports `22`, `8085`, `8443`).
3. Clonage du dépôt applicatif depuis GitHub et gestion des variables d'environnement (`.env`).
4. Génération d'un certificat **SSL/TLS** pour le chiffrement HTTPS.
5. Lancement idempotent des conteneurs avec `docker compose up -d --build`.

## Utilisation
```bash
cp inventory.ini.example inventory.ini
# Renseignez l'IP de votre serveur dans inventory.ini, puis lancez :
ansible-playbook -i inventory.ini deploy.yml
```
