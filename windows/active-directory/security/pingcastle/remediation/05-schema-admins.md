# Réduction des privilèges — Administrateurs du schéma

## Constat et risque

PingCastle signale un membre permanent du groupe Schema Admins (+10 points). Le compte Administrateur natif était concerné. Ce groupe autorise des modifications du schéma de la forêt ; son appartenance doit être réservée aux opérations qui le nécessitent.

## Remédiation

Retrait du compte Administrateur natif du groupe Administrateurs du schéma. La méthode exacte de modification n'a pas été consignée. Le compte lui-même n'a pas été supprimé.

## Validation technique

```powershell
Get-ADGroupMember -Identity "Administrateurs du schéma"
```

Résultat observé : aucune sortie, le groupe est vide.

## Validation complémentaire

Vérifier le maintien des accès administratifs nécessaires et relancer PingCastle. Gain attendu : 10 points dans la catégorie Privileged Accounts, sous réserve de validation.

## Référentiel

- [ANSSI — Points de contrôle Active Directory](https://cert.cyber.gouv.fr/uploads/guide-ad.html)
- Rapport PingCastle du laboratoire.
