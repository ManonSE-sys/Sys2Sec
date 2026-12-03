# Protection des unités d'organisation contre la suppression accidentelle

## Constat et risque

Le rapport PingCastle signale des OU non protégées contre la suppression accidentelle (`OU without the accidental deletion protection have been found`). Cette règle est informative et n'ajoute aucun point au score.

La suppression d'une OU peut affecter les objets qu'elle contient et l'application des GPO. La protection repose sur les permissions Active Directory et réduit le risque d'erreur humaine. Elle ne remplace ni les sauvegardes ni la corbeille AD et peut être retirée par un administrateur autorisé.

## État initial

```powershell
Get-ADOrganizationalUnit -Filter {Name -like "*"} -Properties ProtectedFromAccidentalDeletion |
    Format-Table Name, ProtectedFromAccidentalDeletion
```

| OU | ProtectedFromAccidentalDeletion |
|---|---|
| Domain Controllers | False |
| IT | True |

## Remédiation

La commande suivante sélectionne uniquement les OU non protégées et active leur protection :

```powershell
Get-ADOrganizationalUnit -Filter {Name -like "*"} -Properties ProtectedFromAccidentalDeletion |
    Where-Object {$_.ProtectedFromAccidentalDeletion -eq $false} |
    Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $true
```

Cette approche évite de modifier inutilement les OU déjà protégées. En production, vérifier le périmètre et les objets ciblés avant exécution.

## Validation technique

La commande d'inventaire initiale a été exécutée de nouveau.

| OU | Avant | Après |
|---|---|---|
| Domain Controllers | False | True |
| IT | True | True |

Toutes les OU retournées par la commande sont désormais protégées.

## Résultat de l'audit

- Configuration : vérifiée par PowerShell.
- Disparition de la règle PingCastle : à confirmer au prochain scan.
- Impact attendu sur le score : aucun, car la règle est informative.

## Référentiel

- [ANSSI — Points de contrôle Active Directory](https://cert.cyber.gouv.fr/uploads/guide-ad.html)
- Rapport PingCastle du laboratoire, catégorie Privileged Accounts.
