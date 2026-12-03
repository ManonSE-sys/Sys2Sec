# Audit et durcissement Active Directory avec PingCastle

## Présentation

PingCastle est un outil d’audit de sécurité dédié aux environnements Active Directory.

Il permet d’analyser la configuration d’un domaine afin d’identifier des faiblesses de sécurité, de mauvaises pratiques ou des éléments susceptibles d’augmenter la surface d’attaque.

L’outil génère notamment un rapport détaillé permettant de prioriser les risques, d’orienter les actions de remédiation et de suivre l'évolution de la posture de sécurité.

## Contexte

J’ai eu l’occasion d’utiliser PingCastle dans le cadre de précédentes expériences professionnelles sur des environnements Active Directory.

Les rapports et captures issus de ces audits professionnels ne sont plus disponibles.

Afin de consolider et d'actualiser mes connaissances, j’ai réalisé un nouveau projet sur mon laboratoire personnel, consacré à l’audit et au durcissement d’un domaine Active Directory.

Ce projet s’appuie sur :

- l'utilisation de PingCastle ;
- les recommandations de sécurité de l'ANSSI ;
- l'administration Active Directory ;
- la configuration des stratégies de sécurité ;
- la mise en œuvre de mesures de remédiation ;
- la vérification des configurations avec PowerShell ;
- le suivi des résultats d'audit.

L’objectif est de reproduire une démarche structurée d’amélioration de la sécurité d’une infrastructure Active Directory, depuis l’identification des risques jusqu’à la validation des corrections.

---

## Objectifs d'un audit PingCastle

L’utilisation de PingCastle permet notamment de :

- obtenir une vue globale du niveau de sécurité d’un domaine Active Directory ;
- identifier les mauvaises pratiques de configuration ;
- détecter certains comptes ou objets obsolètes ;
- analyser les comptes disposant de privilèges importants ;
- identifier certains risques liés aux relations d’approbation ;
- repérer des configurations ou comportements anormaux ;
- prioriser les actions de remédiation ;
- suivre l’évolution du niveau de sécurité après correction.

## Fonctionnement général

L’un des audits les plus couramment réalisés avec PingCastle est le **Health Check**.

Celui-ci analyse différents éléments de l’environnement Active Directory puis génère un rapport, notamment au format HTML.

Workflow simplifié :

```text
PingCastle
    │
    ▼
Analyse du domaine Active Directory
    │
    ├── Comptes et groupes
    ├── Objets obsolètes
    ├── Comptes privilégiés
    ├── Relations d'approbation
    ├── Politiques et configurations
    └── Anomalies de sécurité
    │
    ▼
Évaluation des risques
    │
    ▼
Rapport HTML
    │
    ▼
Analyse et remédiation
```

## Les principales catégories de risques

PingCastle organise ses principaux indicateurs de risque autour de quatre catégories.

### Stale Objects

Cette catégorie concerne principalement les objets Active Directory devenus anciens ou inutilisés.

Quelques exemples :

- anciens comptes utilisateurs ;
- comptes ordinateurs n’étant plus utilisés ;
- comptes inactifs ;
- objets qui auraient dû être supprimés ou désactivés.

Ces éléments peuvent représenter un risque, notamment lorsqu’un ancien compte reste actif alors qu’il n’est plus nécessaire.

### Privileged Accounts

Cette catégorie concerne les comptes bénéficiant de privilèges élevés dans Active Directory.

L’objectif est notamment d’identifier :

- les comptes membres de groupes administratifs sensibles ;
- une quantité trop importante de comptes privilégiés ;
- de mauvaises pratiques autour des comptes administrateurs ;
- des comptes privilégiés inutilisés ou insuffisamment protégés.

> ⚠️ La compromission d’un compte privilégié peut avoir un impact majeur sur l’ensemble du domaine, voire de la forêt Active Directory.

### Trusts

Les relations d’approbation permettent d'établir des relations de confiance entre plusieurs domaines ou forêts Active Directory.

Une mauvaise configuration de ces relations peut introduire des chemins d’attaque supplémentaires.

L’audit permet donc d’obtenir davantage de visibilité sur les relations existantes et sur les risques potentiels associés.

### Anomalies

Cette catégorie regroupe différents problèmes de configuration ou comportements pouvant présenter un risque pour Active Directory.

Il peut par exemple s’agir :

- de paramètres de sécurité insuffisants ;
- de protocoles ou mécanismes anciens ;
- de mauvaises pratiques de configuration ;
- de paramètres Active Directory trop permissifs.

---

## Analyse du rapport

Le rapport PingCastle ne doit pas être considéré uniquement comme un score à faire diminuer.

Chaque alerte doit être replacée dans le contexte de l’environnement.

| Question | Objectif |
|---|---|
| Quel objet est concerné ? | Identifier précisément la ressource |
| Pourquoi est-ce un risque ? | Comprendre le mécanisme de sécurité |
| Quelle est sa criticité ? | Prioriser les actions |
| Cette configuration est-elle nécessaire ? | Vérifier le besoin métier ou technique |
| Quel est l’impact d’une correction ? | Éviter une régression |
| Quelle remédiation appliquer ? | Corriger de manière adaptée |
| Comment valider la correction ? | Vérifier son efficacité |

Certaines configurations signalées peuvent être justifiées par des contraintes techniques ou opérationnelles.

L’objectif est donc d’utiliser PingCastle comme un outil d’aide à l’analyse et à la décision, et non comme un simple scanner automatique.

## Cycle d'audit et de remédiation

La méthodologie suivie dans ce projet repose sur un cycle d'amélioration continue :

```text
Audit initial
    ↓
Analyse des résultats
    ↓
Identification et priorisation des risques
    ↓
Étude des mesures de remédiation
    ↓
Correction des configurations
    ↓
Validation technique
    ↓
Validation fonctionnelle
    ↓
Nouvel audit
    ↓
Comparaison des résultats
    ↓
Suivi des risques résiduels
```

Cette démarche permet de vérifier les modifications apportées, d'évaluer leur efficacité et de limiter les risques de régression.

---

## 🧪 Mise en pratique en laboratoire

Un audit PingCastle a été réalisé sur mon environnement Active Directory personnel afin d'identifier les configurations nécessitant un renforcement.

Les mesures de remédiation sont documentées individuellement afin de présenter :

- le constat initial ;
- le risque associé ;
- la configuration appliquée ;
- les commandes PowerShell de vérification ;
- les résultats observés ;
- les tests complémentaires à réaliser ;
- les références techniques et recommandations associées.

### Mesures de remédiation

| Remédiation | Objectif | Documentation |
|---|---|---|
| Politique de mots de passe | Renforcer la politique de sécurité du domaine | [Voir la fiche](./remediation/01-password-policy.md) |
| PSO administrateurs | Appliquer une politique spécifique aux comptes privilégiés | [Voir la fiche](./remediation/02-admin-pso.md) |
| Corbeille Active Directory | Améliorer la capacité de récupération des objets supprimés | [Voir la fiche](./remediation/03-ad-recycle-bin.md) |
| Protection des OU | Réduire les risques de suppression accidentelle | [Voir la fiche](./remediation/04-ou-deletion-protection.md) |
| Schema Admins | Limiter les privilèges permanents | [Voir la fiche](./remediation/05-schema-admins.md) |
| Délégation Kerberos | Protéger les comptes administrateurs contre la délégation | [Voir la fiche](./remediation/06-admin-delegation.md) |
| Protected Users | Renforcer la protection des comptes privilégiés | [Voir la fiche](./remediation/07-protected-users.md) |

### Premiers résultats

À la suite du renforcement de la politique de mots de passe du domaine, un audit intermédiaire a permis d'observer une première évolution du score de la catégorie Anomalies.

| Indicateur | Audit initial | Audit intermédiaire |
|---|---:|---:|
| Anomalies | 45 | 35 |

Cette diminution de 10 points est cohérente avec la correction de la politique de longueur minimale des mots de passe.

Elle constitue un résultat intermédiaire et non une évaluation finale de l'ensemble des mesures de durcissement.

---

## Points de vigilance

L'application d'une mesure de durcissement doit tenir compte de son impact sur le fonctionnement de l'infrastructure.

Il est notamment important de :

- vérifier les dépendances techniques ;
- identifier les comptes de service concernés ;
- conserver un accès administratif de secours ;
- tester les modifications avant leur généralisation ;
- documenter les exceptions ;
- prévoir les possibilités de retour arrière lorsque cela est possible ;
- vérifier l'efficacité des corrections.

Une diminution du score PingCastle ne garantit pas, à elle seule, la sécurité complète d'un environnement Active Directory.

---

## Compétences mobilisées

### Administration systèmes

- Administration Windows Server.
- Administration Active Directory.
- Gestion des comptes, groupes et unités d'organisation.
- Configuration des GPO.
- Fine-Grained Password Policies (FGPP).
- Utilisation de PowerShell.

### Cybersécurité

- Audit de sécurité Active Directory.
- Analyse et priorisation des risques.
- Durcissement des configurations.
- Principe du moindre privilège.
- Sécurisation des comptes privilégiés.
- Sécurité Kerberos.
- Protection des objets Active Directory.
- Résilience de l'annuaire.

### Méthodologie

- Analyse des rapports d'audit.
- Identification des actions correctives.
- Suivi des remédiations.
- Validation technique.
- Préparation des tests fonctionnels.
- Documentation technique.
- Suivi des indicateurs de risque.
- Prise en compte des recommandations de sécurité.

---

## Limites du projet

Les résultats et configurations présentés dans ce projet proviennent exclusivement de mon laboratoire personnel.

Aucune donnée issue d'une infrastructure professionnelle n'est publiée.

Les configurations mises en œuvre correspondent au contexte du laboratoire et ne doivent pas être appliquées directement en production sans analyse préalable.

Certaines mesures nécessitent encore des tests fonctionnels ou un nouvel audit afin de confirmer leur efficacité.

PingCastle constitue un outil d'aide à l'évaluation de la sécurité Active Directory. Son utilisation ne remplace pas une analyse de risques approfondie ni une démarche globale de sécurisation du système d'information.

## Références

- [PingCastle — Site officiel](https://www.pingcastle.com/)
- [ANSSI — Points de contrôle Active Directory](https://cert.cyber.gouv.fr/uploads/guide-ad.html)
- [ANSSI — Recommandations relatives à l'authentification multifacteur et aux mots de passe](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe)
- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-ds/)
