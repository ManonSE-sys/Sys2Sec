# Renforcement de la politique de mots de passe du domaine

## Constat et risque

PingCastle a détecté une politique dont la longueur minimale était inférieure à huit caractères, entraînant une pénalité de 10 points. Des mots de passe courts augmentent le risque de compromission par devinette ou recherche exhaustive. Le verrouillage limite les tentatives en ligne, sans protéger contre les attaques hors ligne.

## Mise en œuvre

La Default Domain Policy a été modifiée depuis la console `gpmc.msc` :

`Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies de comptes`

Les paramètres sont répartis entre Stratégie de mot de passe et Stratégie de verrouillage du compte.

## Configuration effective

| Paramètre | Valeur constatée |
|---|---|
| Longueur minimale | 12 caractères |
| Complexité | Activée |
| Historique | 24 |
| Durée minimale | 1 jour |
| Durée maximale | 42 jours |
| Chiffrement réversible | Désactivé |
| Seuil de verrouillage | 5 échecs |
| Durée de verrouillage | 10 minutes |
| Réinitialisation du compteur | 10 minutes |

<!-- Ajouter ici une capture de la GPO. -->

## Vérification

```powershell
Get-ADDefaultDomainPasswordPolicy
```

<!-- Ajouter ici la capture PowerShell. -->

Les valeurs ci-dessus ont été vérifiées par PowerShell. Le score Anomalies est passé de 45 à 35 lors de l'audit intermédiaire. Cette évolution est cohérente avec la disparition de la pénalité de longueur minimale.

## Alignement avec le référentiel

La longueur minimale et la limitation des tentatives s'inscrivent dans les principes de robustesse et de protection contre les attaques en ligne de l'ANSSI. Les valeurs d'historique et de verrouillage sont des choix de configuration du laboratoire. La durée maximale actuelle de 42 jours reste à réexaminer au regard de la recommandation de ne pas imposer systématiquement un renouvellement périodique aux comptes non privilégiés. La complexité Windows native ne garantit pas à elle seule toutes les exigences de composition.

## Références

- [ANSSI — Authentification multifacteur et mots de passe](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe)
- [Microsoft — Stratégie de mot de passe](https://learn.microsoft.com/fr-fr/windows/security/threat-protection/security-policy-settings/password-policy)
