# Politique de confidentialité - UQAM-GPT Postdoc

## Vue d'ensemble

Cette politique de confidentialité décrit comment l'application UQAM-GPT Postdoc collecte, utilise et protège vos données personnelles, conformément aux [exigences du Microsoft Teams Store](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/teams-store-validation-guidelines#privacy-policy).

## URL de Publication

**Documentation wiki** : `git@github.com:michel-heon/uqam-gpt-docs.git`

**URL publique recommandée** :
- Option 1: <https://recherche.uqam.ca/gpt-postdoc/confidentialite>
- Option 2: <https://github.com/michel-heon/uqam-gpt-docs/wiki/Politique-de-Confidentialite>
- Option 3: Page dédiée sur site UQAM avec redirect depuis URL générique

**URL actuelle dans manifest** : <https://uqam.ca/siteweb/confidentialite> (générique UQAM)

## Exigences Microsoft Teams Store

### 1. Accessibilité
- **HTTPS obligatoire**
- **Aucune authentification requise** pour consulter
- **Domaine propre** (uqam.ca ou github.com acceptable)
- **Pas de liens AppSource** dans le contenu
- **Pas de liens commerciaux** vers marketplace

### 2. Contenu Obligatoire

#### A. Informations Générales
```markdown
# Politique de Confidentialité - UQAM-GPT Postdoc

**Date de dernière mise à jour** : 2025-11-20

**Application concernée** : UQAM-GPT Postdoc (Microsoft Teams Agent)

**Éditeur** : Université du Québec à Montréal (UQAM)  
Vice-rectorat à la recherche, à la création et à la diffusion (VRRCD)

**Contact** : Michel Héon
```

#### B. Collecte de Données

Doit spécifier **QUELLES** données sont collectées :

```markdown
## Données Collectées

### Données Utilisateur
- **Identité Microsoft Teams** : ID utilisateur, nom d'affichage, adresse email (AAD)
- **Conversations** : Questions posées au bot, historique conversationnel
- **Métadonnées** : Horodatage, canal/groupe Teams, langue préférée

### Données Techniques
- **Logs d'utilisation** : Requêtes API, temps de réponse, erreurs
- **Diagnostics** : Traces d'exécution Azure AI Search, Application Insights
- **Performance** : Métriques d'utilisation du modèle GPT-4o

### Données NON Collectées
- Localisation géographique précise
- Numéro de téléphone
- Informations de paiement (app gratuite)
- Données de santé ou biométriques
```

#### C. Stockage et Rétention

Doit spécifier **OÙ** et **COMBIEN DE TEMPS** :

```markdown
## Stockage des Données

### Localisation Géographique
- **Région Azure** : Canada Centre (Toronto) et Canada Est (Québec)
- **Conformité** : PIPEDA (Canada) et Loi 25 (Québec)
- **Résidence des données** : 100% des données au Canada

### Infrastructure
- **Conversations** : Azure Cosmos DB (chiffrement at-rest AES-256)
- **Recherche vectorielle** : Azure AI Search (index sécurisé)
- **Logs/Diagnostics** : Azure Application Insights (logs anonymisés)
- **Secrets** : Azure Key Vault (HSM-backed)

### Durée de Rétention
| Type de Données | Durée | Justification |
|-----------------|-------|---------------|
| Historique conversations | 90 jours | Support utilisateur, amélioration continue |
| Logs diagnostics | 30 jours | Débogage, performance monitoring |
| Métriques anonymisées | 1 an | Statistiques d'usage, rapports |
| Signalements problèmes | 2 ans | Conformité légale, audit |

### Suppression Automatique
- Conversations > 90 jours : **Purge automatique** via Azure Cosmos DB TTL
- Utilisateur quitte l'organisation : **Suppression immédiate** (webhook AAD)
```

#### D. Utilisation des Données

Doit spécifier **POURQUOI** les données sont utilisées :

```markdown
## Utilisation des Données

### Finalités Principales
1. **Assistance conversationnelle** : Répondre aux questions sur programmes postdoctoraux
2. **Récupération contextuelle (RAG)** : Recherche dans documentation UQAM
3. **Historique conversationnel** : Maintenir le contexte des échanges

### Finalités Secondaires
4. **Amélioration du service** : Analyser questions fréquentes, identifier lacunes documentaires
5. **Support technique** : Diagnostiquer erreurs, optimiser performances
6. **Conformité légale** : Répondre à signalements, audits sécurité

### Utilisations INTERDITES
- Vente ou partage à des tiers commerciaux
- Publicité ciblée ou profilage marketing
- Entraînement de modèles IA tiers (hors Azure OpenAI)
- Surveillance des employés ou évaluation de performance
```

#### E. Partage et Divulgation

Doit spécifier **AVEC QUI** les données sont partagées :

```markdown
## Partage des Données

### Partage Technique (Sous-traitants)
- **Microsoft Azure** : Hébergement infrastructure (Canada)
- **Azure OpenAI Service** : Traitement des requêtes IA (sans entraînement modèle)
- **Application Insights** : Monitoring (Microsoft, données anonymisées)

**Contrats de protection** : Tous les sous-traitants sont liés par :
- Data Processing Agreements (DPA) Microsoft
- Clauses RGPD standard européennes
- Conformité Loi 25 (Québec)

### Partage Organisationnel
- **Administrateurs UQAM** : Accès restreint pour support technique
- **Équipe VRRCD** : Accès lecture seule pour statistiques agrégées

### Divulgation Légale
L'UQAM peut divulguer des données si **requis par la loi** :
- Ordonnance judiciaire canadienne
- Demande gouvernementale légitime
- Protection des droits de l'UQAM ou sécurité publique

**Notification** : L'utilisateur sera informé sauf si interdit légalement.
```

#### F. Sécurité et Contrôles

Doit spécifier **COMMENT** les données sont protégées :

```markdown
## Mesures de Sécurité

### Protection Technique
- **Chiffrement en transit** : TLS 1.3 pour toutes les communications
- **Chiffrement au repos** : AES-256 dans Cosmos DB et Azure Storage
- **Authentification** : Microsoft Entra ID (AAD) avec SSO
- **Autorisation** : RBAC (Role-Based Access Control) Azure
- **Gestion secrets** : Azure Key Vault (rotation automatique)
- **Monitoring** : Détection d'intrusions, alertes sécurité 24/7

### Protection Organisationnelle
- **Accès minimal** : Principe du moindre privilège
- **Logs d'audit** : Traçabilité complète des accès administrateurs
- **Formation** : Personnel sensibilisé à la protection des données
- **Révision régulière** : Audits trimestriels des accès

### Conformité et Certifications
- **ISO 27001** : Certification Microsoft Azure
- **SOC 2 Type II** : Compliance Azure
- **PIPEDA** : Loi canadienne sur la protection des renseignements personnels
- **Loi 25** : Loi modernisant des dispositions législatives en matière de protection des renseignements personnels (Québec)
```

#### G. Droits des Utilisateurs

Doit spécifier **DROITS** de l'utilisateur :

```markdown
## Vos Droits

En vertu de la **Loi 25 (Québec)** et du **PIPEDA (Canada)**, vous disposez des droits suivants :

### 1. Droit d'Accès
**Obtenir une copie** de vos données personnelles collectées.

**Comment** : Envoyer demande à Michel Héon avec objet "Demande d'accès - UQAM-GPT"

**Délai** : Réponse sous 30 jours

### 2. Droit de Rectification
**Corriger des données inexactes** ou incomplètes.

**Comment** : Email avec détails des corrections requises

**Délai** : Traitement sous 15 jours

### 3. Droit de Suppression
**Demander l'effacement** de vos données personnelles.

**Comment** : Email avec demande explicite de suppression

**Délai** : Suppression effective sous 7 jours (conversations + logs)

**Limitations** : Données requises pour conformité légale (signalements) conservées jusqu'à expiration légale.

### 4. Droit d'Opposition
**S'opposer au traitement** de vos données pour finalités secondaires (amélioration, statistiques).

**Comment** : Email avec indication des traitements refusés

**Impact** : Fonctionnalités principales maintenues, statistiques anonymisées uniquement

### 5. Droit de Portabilité
**Récupérer vos données** dans format structuré, couramment utilisé, lisible par machine.

**Format fourni** : JSON avec historique conversations, horodatages, métadonnées

**Comment** : Email avec demande d'export

**Délai** : Export fourni sous 15 jours

### 6. Droit de Plainte
**Déposer une plainte** auprès de l'autorité de protection des données.

**Québec** : Commission d'accès à l'information (CAI)  
- Site : [www.cai.gouv.qc.ca](https://www.cai.gouv.qc.ca/)
- Téléphone : 1-888-528-7741

**Canada** : Commissariat à la protection de la vie privée  
- Site : [www.priv.gc.ca](https://www.priv.gc.ca/)
- Téléphone : 1-800-282-1376
```

#### H. Informations de Contact

Doit spécifier **CONTACT** clair pour questions :

```markdown
## Contact et Questions

### Responsable de la Protection des Données

**Nom** : Michel Héon, Ph.D.  
**Fonction** : Coordonnateur technique UQAM-GPT  
**Organisation** : UQAM - Vice-rectorat à la recherche, à la création et à la diffusion (VRRCD)

**Contact** : Michel Héon  
**Téléphone** : [À compléter si disponible]  
**Adresse postale** :  
Université du Québec à Montréal  
405, rue Sainte-Catherine Est  
Montréal (Québec) H2L 2C4  
Canada

### Temps de Réponse
- **Demandes générales** : 5 jours ouvrables
- **Demandes d'accès/suppression** : 30 jours (maximum légal)
- **Incidents sécurité** : 72 heures (notification obligatoire)

### Support Technique
- **Contact** : Michel Héon
- **Signalement problème** : Via bouton "Signaler un problème" dans l'app
- **Documentation** : [URL wiki uqam-gpt-docs]
```

#### I. Modifications de la Politique

Doit spécifier **MISES À JOUR** futures :

```markdown
## Modifications de cette Politique

### Notification des Changements
L'UQAM se réserve le droit de **modifier cette politique** à tout moment. En cas de changement :

1. **Notification in-app** : Message dans Teams au prochain usage
2. **Email** : Envoi à tous les utilisateurs actifs (si changement majeur)
3. **Historique** : Versions précédentes archivées sur wiki

### Version et Historique

| Version | Date | Changements Principaux |
|---------|------|------------------------|
| 1.0 | 2025-11-20 | Version initiale pour publication Teams Store |

### Acceptation Implicite
**Utilisation continue** = Acceptation des modifications.  
Si vous refusez les modifications, cessez d'utiliser l'application.
```

#### J. Conformité Légale Spécifique

Doit mentionner **LOIS APPLICABLES** :

```markdown
## Cadre Légal et Juridiction

### Lois Applicables
Cette politique est régie par :

1. **Loi 25 (Québec)** : Loi modernisant des dispositions législatives en matière de protection des renseignements personnels
2. **PIPEDA (Canada)** : Loi sur la protection des renseignements personnels et les documents électroniques
3. **RGPD (Europe)** : Si utilisateurs européens (applicabilité extraterritoriale)
4. **Loi sur l'accès à l'information** : Transparence administrative UQAM

### Juridiction
**Tribunaux compétents** : Tribunaux du Québec (Montréal)

**Langue** : En cas de conflit entre versions linguistiques, la version **française** prévaut.

### Conformité Microsoft Teams
Cette application respecte les [Microsoft Teams Store policies](https://learn.microsoft.com/en-us/legal/marketplace/certification-policies#1140-teams) et les [Microsoft Privacy Standards](https://privacy.microsoft.com/).
```

## Checklist de Conformité

Avant publication sur le wiki, vérifier :

### Contenu Obligatoire
- [ ] Collecte de données : QUOI est collecté (spécifique)
- [ ] Stockage : OÙ et COMBIEN DE TEMPS
- [ ] Utilisation : POURQUOI les données sont utilisées
- [ ] Partage : AVEC QUI (sous-traitants, tiers)
- [ ] Sécurité : COMMENT protégées (technique + organisationnel)
- [ ] Droits utilisateur : Accès, rectification, suppression, opposition, portabilité
- [ ] Contact : Email + téléphone + adresse postale
- [ ] Modifications : Processus de mise à jour, notification

### Conformité Technique
- [ ] URL HTTPS (obligatoire)
- [ ] Pas d'authentification requise pour lire
- [ ] Domaine propre (uqam.ca ou github.com acceptable)
- [ ] Aucun lien AppSource dans le contenu
- [ ] Aucun lien commerce/marketplace

### Conformité Légale
- [ ] Mention Loi 25 (Québec)
- [ ] Mention PIPEDA (Canada)
- [ ] Contact Commission d'accès à l'information (CAI)
- [ ] Délais conformes (30 jours accès, 15 jours rectification, 7 jours suppression)

### Langue et Traduction
- [ ] Version française (principale)
- [ ] Version anglaise (Teams Store international)
- [ ] Mention : "En cas de conflit, version FR prévaut"

## Publication sur Wiki

### Étapes de Publication

1. **Cloner le dépôt de documentation** :
```bash
git clone git@github.com:michel-heon/uqam-gpt-docs.git
cd uqam-gpt-docs
```

2. **Créer la page wiki** (Markdown) :
```bash
# Créer fichier dans /wiki ou Pages GitHub
touch Politique-de-Confidentialite.md
```

3. **Copier le contenu** depuis template ci-dessus

4. **Compléter les champs** :
- Téléphone contact (si disponible)
- URL wiki finale
- Statistiques spécifiques (nombre utilisateurs, requêtes/jour)

5. **Publier et obtenir l'URL publique**

6. **Mettre à jour le manifest** :
```json
{
  "developer": {
    "privacyUrl": "https://[URL_WIKI_FINALE]"
  }
}
```

7. **Tester l'accessibilité** :
```bash
curl -I https://[URL_WIKI_FINALE]
# Vérifier : HTTP 200, pas de redirect 401/403
```

## URL Recommandées

### Option 1 : GitHub Wiki (Recommandé pour démarrage rapide)

<https://github.com/michel-heon/uqam-gpt-docs/wiki/Politique-de-Confidentialite>

**Avantages** :
- Déploiement immédiat
- HTTPS natif
- Pas d'authentification
- Versioning Git intégré
- Édition Markdown simple

**Inconvénients** :
- Domaine github.com (pas uqam.ca)
- Moins "officiel" pour utilisateurs

### Option 2 : Site UQAM dédié (Recommandé pour production)

<https://recherche.uqam.ca/gpt-postdoc/confidentialite>

**Avantages** :
- Domaine institutionnel (uqam.ca)
- Intégration avec site UQAM existant
- Crédibilité maximale

**Inconvénients** :
- Nécessite coordination avec équipe web UQAM
- Délai de publication plus long

### Option 3 : GitHub Pages Custom Domain

<https://gpt-postdoc.recherche.uqam.ca/confidentialite>

**Avantages** :
- Domaine UQAM + flexibilité GitHub
- Mise à jour rapide via Git

**Inconvénients** :
- Configuration DNS requise

## Prochaines Étapes

1. **Valider le contenu** : Révision par équipe juridique/VRRCD
2. **Compléter les champs manquants** : Téléphone, statistiques
3. **Publier sur wiki** `uqam-gpt-docs`
4. **Obtenir URL finale**
5. **Mettre à jour manifest.json** avec nouvelle URL
6. **Tester accessibilité** (curl, navigateur)

## Références

- [Teams Store Privacy Policy Requirements](https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/appsource/prepare/teams-store-validation-guidelines#privacy-policy)
- [Loi 25 (Québec)](https://www.legisquebec.gouv.qc.ca/)
- [PIPEDA (Canada)](https://www.priv.gc.ca/fr/sujets-lies-a-la-protection-de-la-vie-privee/lois-sur-la-protection-des-renseignements-personnels-au-canada/la-loi-sur-la-protection-des-renseignements-personnels-et-les-documents-electroniques-pipeda/)
- [Microsoft Privacy Standards](https://privacy.microsoft.com/)

---

**Auteur** : Michel Héon Ph.D. (UQAM/VRRCD)  
**Date** : 2025-11-20  
**Status** : Spécifications prêtes pour publication wiki
