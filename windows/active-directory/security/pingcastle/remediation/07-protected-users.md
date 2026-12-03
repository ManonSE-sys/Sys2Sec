# Renforcement des comptes privilégiés — Protected Users

## Constat et risque

PingCastle détecte deux administrateurs absents du groupe Protected Users (+10 points). Ce groupe réduit l'exposition des identifiants en imposant des restrictions d'authentification, notamment concernant NTLM et la délégation Kerberos, selon les prérequis du domaine.

## Remédiation

Le compte Admin1 a été ajouté au groupe Protected Users. Le compte Administrateur natif n'y figure pas. La méthode exacte de modification n'a pas été consignée.

## Validation technique

```powershell
Get-ADGroupMember -Identity "Protected Users" |
    Select-Object Name
```

| Compte | Appartenance observée |
|---|---|
| Admin1 | Oui |
| Administrateur | Non |

<!-- Ajouter la capture PowerShell anonymisée. -->

## Tests fonctionnels à réaliser

- Ouvrir une nouvelle session avec Admin1.
- Vérifier les accès aux consoles et outils d'administration nécessaires.
- Vérifier la disponibilité d'un accès administratif de secours avant toute extension de la mesure.
- Relancer PingCastle pour identifier la pénalité résiduelle.

## État et arbitrage

Remédiation partielle : l'appartenance d'Admin1 est vérifiée, mais la compatibilité fonctionnelle n'est pas encore confirmée. Conserver temporairement un compte de secours hors du groupe est une proposition de prudence, non un arbitrage définitif confirmé. Le gain de points n'est pas présumé.

## Référentiel

- [ANSSI — Points de contrôle Active Directory](https://cert.cyber.gouv.fr/uploads/guide-ad.html)
- Rapport PingCastle du laboratoire.
