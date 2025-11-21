# UQAM-GPT Documentation Wiki

Ce dépôt Git contient la documentation wiki pour l'écosystème **UQAM-GPT**, une famille d'agents conversationnels intelligents développés par l'Université du Québec à Montréal (UQAM).

## Structure du Wiki

Le wiki est organisé en **structure multi-projets** pour supporter plusieurs applications UQAM-GPT :

```
uqam-gpt-docs.wiki/
├── README.md (ce fichier)
├── Home.md (page d'accueil - vue d'ensemble de l'écosystème)
├── postdoc/ (UQAM-GPT Postdoc - assistance programmes postdoctoraux)
│   ├── Home.md
│   ├── Guide-Demarrage-Rapide.md
│   ├── FAQ.md
│   ├── Politique-de-Confidentialite.md
│   ├── Conditions-Utilisation.md
│   ├── Support.md
│   ├── Signalement-Problemes.md
│   └── Configuration-URLs-Manifest.md
├── seuqam/ (UQAM-GPT SeUQAM - à venir)
│   └── ...
├── laboratoire/ (UQAM-GPT Laboratoire - à venir)
│   └── ...
└── approvisionnement/ (UQAM-GPT Approvisionnement - à venir)
    └── ...
```

## Projets UQAM-GPT

### 🎓 UQAM-GPT Postdoc (Actif)

Agent conversationnel pour l'assistance aux programmes postdoctoraux de l'UQAM.

- **Documentation** : [postdoc/Home.md](postdoc/Home.md)
- **Repository** : [uqam-gpt-postdoc-teams](https://github.com/UQAM-RECHERCHE/uqam-gpt-postdoc-teams)
- **Statut** : ✅ En production
- **Plateforme** : Microsoft Teams

### 🔐 UQAM-GPT SeUQAM (À venir)

Agent conversationnel pour le Service des équipements de l'UQAM.

- **Documentation** : À venir
- **Statut** : 🚧 En développement

### 🔬 UQAM-GPT Laboratoire (À venir)

Agent conversationnel pour la gestion des laboratoires de recherche.

- **Documentation** : À venir
- **Statut** : 📋 Planifié

### 🛒 UQAM-GPT Approvisionnement (À venir)

Agent conversationnel pour le Service des approvisionnements.

- **Documentation** : À venir
- **Statut** : 📋 Planifié

## Architecture Commune

Tous les projets UQAM-GPT partagent une architecture technique commune :

- **LLM** : GPT-4o (Azure OpenAI Service)
- **Base de données** : Azure Cosmos DB (historique conversations)
- **Recherche** : Azure AI Search (indexation documentation)
- **Secrets** : Azure Key Vault
- **Hébergement** : Canada (Toronto + Québec)
- **Framework** : Teams AI Library + Bot Framework SDK
- **Runtime** : Node.js 20 LTS

## Conformité et Sécurité

Tous les projets respectent :

- **Loi 25** (Québec) - Protection des renseignements personnels
- **PIPEDA** (Canada) - Protection des données personnelles
- **ISO 27001** - Gestion de la sécurité de l'information
- **Résidence des données** : 100% Canada
- **Chiffrement** : TLS 1.3 (transit), AES-256 (repos)
- **Rétention** : 90 jours maximum

## Pour les Contributeurs

### Ajouter/Modifier la Documentation d'un Projet

Chaque projet a son propre Makefile avec des règles de déploiement wiki :

```bash
# Depuis le répertoire du projet
cd appPackage
make wiki-deploy MSG="description des changements"
```

### Convention de Nommage des Commits

Les commits wiki doivent être préfixés par le nom du projet :

```
postdoc: mise à jour FAQ
seuqam: ajout guide installation
laboratoire: correction politique confidentialité
```

### Fichiers Requis par Projet

Chaque projet doit fournir ces fichiers :

- `Home.md` - Page d'accueil du projet
- `Guide-Demarrage-Rapide.md` - Installation et première utilisation
- `FAQ.md` - Questions fréquentes
- `Politique-de-Confidentialite.md` - Politique de confidentialité
- `Conditions-Utilisation.md` - Conditions d'utilisation
- `Support.md` - Support technique et contact
- `Signalement-Problemes.md` - Procédure de signalement
- `Configuration-URLs-Manifest.md` (optionnel) - Configuration technique

### Page d'Accueil Racine

La page `Home.md` à la racine du wiki sert de **portail d'entrée** pour tout l'écosystème UQAM-GPT. Elle est maintenue par le projet **postdoc** (premier projet) et doit être mise à jour lorsque de nouveaux projets sont ajoutés.

```bash
# Depuis le projet postdoc
cd appPackage
make wiki-deploy MSG="ajout nouveau projet XYZ"
```

## URLs du Wiki

- **Racine** : <https://github.com/michel-heon/uqam-gpt-docs/wiki>
- **Postdoc** : <https://github.com/michel-heon/uqam-gpt-docs/wiki/postdoc/Home>
- **SeUQAM** : <https://github.com/michel-heon/uqam-gpt-docs/wiki/seuqam/Home> (à venir)
- **Laboratoire** : <https://github.com/michel-heon/uqam-gpt-docs/wiki/laboratoire/Home> (à venir)
- **Approvisionnement** : <https://github.com/michel-heon/uqam-gpt-docs/wiki/approvisionnement/Home> (à venir)

## Dépannage

### Le wiki ne se met pas à jour

1. Vérifiez que vous avez poussé vos changements : `git push`
2. GitHub Wiki peut prendre quelques minutes pour synchroniser
3. Videz le cache de votre navigateur (Ctrl+F5)

### Conflit de fusion (merge conflict)

Si deux projets modifient le wiki simultanément :

```bash
cd appPackage/.wiki-deploy
git pull --rebase
# Résoudre les conflits manuellement
git add .
git rebase --continue
git push
```

### Erreur de permissions SSH

Assurez-vous que votre clé SSH est configurée :

```bash
ssh -T git@github.com
# Devrait afficher : "Hi username! You've successfully authenticated..."
```

## Équipe

**Développement et Maintenance**  
Michel Héon, Ph.D.  
Vice-rectorat à la recherche, à la création et à la diffusion (VRRCD)  
Université du Québec à Montréal (UQAM)

## Licence

La documentation est fournie sous licence **Creative Commons BY-NC-ND 4.0** :

- **BY** : Attribution requise
- **NC** : Pas d'utilisation commerciale
- **ND** : Pas de modifications

Le code source des projets peut avoir des licences différentes (voir chaque repository).

## Contact

Pour toute question sur ce wiki ou l'écosystème UQAM-GPT :

- **Email** : Consultez la page Support de chaque projet
- **Issues** : Ouvrez un ticket dans le repository du projet concerné
- **Documentation technique** : Voir `docs/WIKI_STRUCTURE.md` dans chaque projet

## Métadonnées

**Dernière mise à jour** : 2025-11-21  
**Projets actifs** : 1/4 (Postdoc)  
**Structure wiki** : Multi-projets v1.0
