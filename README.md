# MCJ Stock — APK de test

Les versions installables de **MCJ Stock**, destinées aux essais.
Le code source vit ailleurs (`mcj-stock-api` et `mcj-stock-mobile`) ; ce dépôt
ne porte que les binaires et leur mode d'emploi.

---

## Télécharger

Les APK sont publiés dans l'onglet **Releases** de ce dépôt. Prendre la plus
récente.

## Installer sur un téléphone Android

1. Ouvrir le lien de téléchargement **depuis le téléphone**.
2. Android demandera l'autorisation d'installer une application « de source
   inconnue » — c'est normal pour une application qui ne vient pas du Play
   Store. Accepter pour le navigateur utilisé.
3. Ouvrir le fichier téléchargé et installer.

> ⚠️ **Si une version précédente est déjà installée et que l'installation
> échoue**, désinstaller d'abord l'ancienne. Les APK de test sont signés avec
> une clé provisoire, et Android refuse de remplacer une application par une
> autre signature.

## Se connecter

L'application pointe sur le **serveur de test**
(`https://test-mcj-stock.yds-stock.com`), garni de données **fictives**.

| Rôle | Identifiant | Mot de passe |
|---|---|---|
| Administrateur | `direction@demo.test` | `motdepasse123` |
| Responsable Gros | `gros@demo.test` | `motdepasse123` |
| Magasinier | `magasinier@demo.test` | `motdepasse123` |
| Responsable Boutique | `boutique@demo.test` | `motdepasse123` |
| Caissière | `caisse@demo.test` | `motdepasse123` |

Se connecter avec **plusieurs comptes successivement** est le meilleur moyen de
vérifier les autorisations : chaque profil ne voit pas la même application.

---

## 🔴 Ce que ces APK ne sont pas

- **Ce n'est pas la version de production.** Le serveur est un serveur de test,
  les données sont inventées, et tout peut être remis à zéro sans préavis.
- **La signature est provisoire.** L'APK définitif, signé de la vraie clé, ne
  s'installera pas par-dessus : il faudra désinstaller.
- **Le nom et l'icône sont génériques.** La personnalisation par entreprise
  (icône, nom, logo du client) fait l'objet d'un lot à venir.
