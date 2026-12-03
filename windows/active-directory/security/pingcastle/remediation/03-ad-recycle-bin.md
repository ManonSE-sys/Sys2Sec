# Activation de la corbeille Active Directory

## Constat et risque

Le rapport intermédiaire PingCastle signale que la corbeille AD n'est pas activée (+10 points). L'absence de cette fonctionnalité complique la récupération d'objets supprimés accidentellement. La corbeille améliore la capacité de restauration logique, sans remplacer une sauvegarde Active Directory.

## Mise en œuvre

La corbeille Active Directory a été activée dans le laboratoire. La procédure graphique de référence consiste à ouvrir le Centre d'administration Active Directory (`dsac.exe`), sélectionner le domaine, puis choisir l'action d'activation de la corbeille et confirmer.

L'activation est irréversible et concerne la forêt. Les objets supprimés avant l'activation ne bénéficient pas de cette fonctionnalité.

## Vérification technique

```powershell
Get-ADOptionalFeature -Filter 'Name -eq "Recycle Bin Feature"' |
    Select-Object Name, EnabledScopes
```

Le résultat observé présente un champ `EnabledScopes` non vide, incluant la partition de configuration de la forêt. L'activation est confirmée.


## Résultats

| Contrôle | État |
|---|---|
| Activation de la fonctionnalité | Confirmée |
| Restauration fonctionnelle | À tester |
| Disparition de la règle PingCastle | À vérifier |

Le gain attendu est de 10 points dans la catégorie Comptes privilégiés, sous réserve de confirmation lors du prochain audit.
