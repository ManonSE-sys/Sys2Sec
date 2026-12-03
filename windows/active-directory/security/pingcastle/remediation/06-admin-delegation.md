# Protection des comptes administrateurs contre la délégation Kerberos

## Constat et risque

PingCastle identifie deux comptes administrateurs dépourvus de l'attribut de protection contre la délégation (+20 points). La délégation peut permettre à un service d'accéder à une ressource au nom d'un utilisateur ; son usage avec des comptes privilégiés augmente le risque de compromission.

## Remédiation

L'option « Le compte est sensible et ne peut pas être délégué » a été activée pour les deux comptes administrateurs. La méthode exacte de modification n'a pas été consignée.

## Validation technique

```powershell
Get-ADGroupMember -Identity "Admins du domaine" -Recursive |
    Where-Object {$_.objectClass -eq "user"} |
    Get-ADUser -Properties AccountNotDelegated |
    Select-Object Name, AccountNotDelegated
```

| Compte | AccountNotDelegated |
|---|---|
| Administrateur | True |
| Admin1 | True |

Les deux comptes retournés sont protégés. Cette vérification porte sur les membres du groupe Admins du domaine et non sur tous les comptes privilégiés possibles de la forêt.

## Validation complémentaire

Vérifier les usages administratifs légitimes et relancer PingCastle. Gain attendu : 20 points si la règle disparaît entièrement.

## Référentiel

- [ANSSI — Points de contrôle Active Directory](https://cert.cyber.gouv.fr/uploads/guide-ad.html)
- Rapport PingCastle du laboratoire.
