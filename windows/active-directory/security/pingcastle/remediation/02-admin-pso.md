# Politique de mots de passe affinée pour les administrateurs

## Objectif

Appliquer une politique renforcée aux comptes privilégiés sans modifier les exigences de tous les utilisateurs. Les Fine-Grained Password Policies (FGPP) reposent sur des Password Settings Objects (PSO), affectés aux utilisateurs ou aux groupes de sécurité globaux, et non aux OU.

## Mise en œuvre

Dans le Centre d'administration Active Directory (`dsac.exe`), ouvrir le domaine, puis `System > Password Settings Container`. Créer un objet de paramètres de mot de passe et l'associer au groupe **Admins du domaine**.

| Paramètre | Valeur effective |
|---|---|
| Nom | PSO-Administrateurs |
| Priorité | 10 |
| Longueur minimale | 16 caractères |
| Complexité | Activée |
| Historique | 24 |
| Durée minimale | 1 jour |
| Durée maximale | 42 jours |
| Chiffrement réversible | Désactivé |
| Seuil de verrouillage | 10 échecs |
| Durée de verrouillage | 15 minutes |
| Réinitialisation du compteur | 15 minutes |
| Cible | Admins du domaine |

<!-- Ajouter ici la capture de la PSO. -->

## Validation

Un compte de test `Admin1`, membre du groupe Admins du domaine, a été créé. La commande suivante a confirmé que la PSO est effectivement appliquée à ce compte :

```powershell
Get-ADUserResultantPasswordPolicy -Identity "Admin1"
```

<!-- Ajouter ici la capture du résultat PowerShell anonymisé. -->

Commandes complémentaires de contrôle :

```powershell
Get-ADFineGrainedPasswordPolicy -Identity "PSO-Administrateurs"
Get-ADFineGrainedPasswordPolicySubject -Identity "PSO-Administrateurs"
```

Une priorité numérique plus faible est prioritaire entre PSO de même niveau d'affectation. Une PSO directement affectée à un utilisateur prévaut sur celles héritées des groupes. Aucun `gpupdate` n'est nécessaire.

⚠️ La création de la PSO ne force pas immédiatement le remplacement des mots de passe existants. L'ajout d'un compte privilégié a également été suivi d'une hausse du score Comptes privilégiés ; sa cause exacte reste à confirmer.

## Références

- [ANSSI — Authentification multifacteur et mots de passe](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe)
- [Microsoft — Stratégies de mots de passe affinées](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-ds/get-started/adac/fine-grained-password-policies)
