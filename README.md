# RestoChef — Logiciel complet de gestion de restaurant

Gestion d'un restaurant : salles et tables, menu et recettes, prises de commandes, cuisine, serveurs, livraisons, caisse, achats, stock d'ingrédients et réservations.

**Secteur :** Restauration · **Technologies :** PHP 7 ou 8 + MySQL/MariaDB (PDO), HTML/CSS/JS sans dépendance · **Base :** `gestion_restaurant`

## Installation rapide (local)

1. Installez **XAMPP** (ou WAMP / Laragon) avec PHP 7.0 ou plus récent (PHP 7.x et 8.x sont pris en charge), puis démarrez **Apache** et **MySQL**.
2. Copiez le dossier `11-restaurant` dans `C:\xampp\htdocs\` (Linux : `/opt/lampp/htdocs/`).
3. Créez la base de données, au choix :
   - **Automatique** : ouvrez `http://localhost/11-restaurant/public/install.php` et cliquez sur « Créer la base » ;
   - **phpMyAdmin** : `http://localhost/phpmyadmin` → onglet *Importer* → fichier `database/schema.sql` ;
   - **Ligne de commande** : `mysql -u root -p < database/schema.sql`.
4. Si votre MySQL a un mot de passe, modifiez `config/config.php` (`user`, `pass`). La base s'appelle `gestion_restaurant`.
5. Ouvrez `http://localhost/11-restaurant/public/` et connectez-vous avec `admin@restaurant.local` / `admin123`.
6. Changez le mot de passe administrateur (menu « Mon profil ») et supprimez `public/install.php` en production.


## Modules

| Module | Groupe | Table |
|---|---|---|
| Salles | Salle | `salles` |
| Tables | Salle | `tables_resto` |
| Personnel de salle | Personnel | `serveurs` |
| Catégories du menu | Menu | `categories_menu` |
| Plats et boissons | Menu | `plats` |
| Ingrédients | Stock | `ingredients` |
| Fiches techniques (recettes) | Menu | `recettes` |
| Clients | Clients | `clients` |
| Réservations | Clients | `reservations` |
| Commandes | Service | `commandes` |
| Lignes de commande | Service | `lignes_commande` |
| Encaissements | Caisse | `paiements` |
| Achats d'ingrédients | Stock | `achats` |
| Sorties d'ingrédients | Stock | `sorties_stock` |
| Dépenses | Caisse | `depenses` |

Plus : tableau de bord, rapports, utilisateurs et rôles, journal d'audit, exports CSV, impression.

## Comptes de démonstration

Mot de passe pour tous : `admin123`

- **Administrateur** : `admin@restaurant.local`
- **Gérant** : `gerant@restaurant.local`
- **Serveur** : `serveur@restaurant.local`
- **Chef de cuisine** : `cuisinier@restaurant.local`
- **Caissier** : `caissier@restaurant.local`
- **Économe / magasinier** : `magasinier@restaurant.local`
- **Client** : `client@restaurant.local`

## Espaces en ligne

Chaque usager se connecte avec son propre compte et ne voit que ses données (le compte est relié à sa fiche par l'adresse e-mail).

- **Espace client** — compte de démonstration `client@restaurant.local` : Réservez une table, consultez le menu du jour et retrouvez vos commandes et points de fidélité. Actions en ligne : Réserver une table.

Pour ouvrir un espace à une nouvelle personne : créez un utilisateur avec le rôle correspondant et la même adresse e-mail que sa fiche.

## Documentation

Le cahier des charges complet se trouve dans [`docs/cahier_des_charges.md`](docs/cahier_des_charges.md).
