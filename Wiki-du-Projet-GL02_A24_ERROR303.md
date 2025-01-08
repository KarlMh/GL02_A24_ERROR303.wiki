# Wiki du Projet GL02_A24_ERROR303

## Aperçu du Projet
GL02_A24_ERROR303 est un outil de ligne de commande conçu pour gérer et analyser les plannings des salles de classe à partir de fichiers structurés au format `.cru`.  
Il permet de :
- Visualiser les taux d'occupation.
- Rechercher des salles disponibles.
- Générer des plannings personnalisés.
- Et bien plus encore.

---

## Table des Matières
1. [Prérequis](#prérequis)
2. [Installation](#installation)
3. [Structure des Menus](#structure-des-menus)
4. [Détails des Commandes](#détails-des-commandes)
   - [Commandes du Menu Principal](#commandes-du-menu-principal)
   - [Commandes du Menu Recherche](#commandes-du-menu-recherche)
5. [Spécifications Techniques](#spécifications-techniques)
6. [Dépannage](#dépannage)
7. [Contributeurs](#contributeurs)

---

## Prérequis
- **Node.js** : Version 14 ou supérieure.
- **npm** : Gestionnaire de paquets Node.js.

---

## Installation
1. Clonez le dépôt :
    ```bash
    git clone https://github.com/KarlMh/GL02_A24_ERROR303.git
    cd GL02_A24_ERROR303
    npm install
    ```
2. Lancez l'application :
    ```bash
    node main.js
    ```

---

## Structure des Menus

### Menu Principal
1. Faire une recherche (Menu Recherche).
2. Visuel taux d'occupation de chaque salle (SPEC 9).
3. Générer son emploi du temps en ICalendar (SPEC 6).
4. Vérifier les chevauchements (SPEC 7).
5. Classement des salles par capacité (SPEC 8).
6. Quitter : Ferme l'application.

### Menu Recherche
1. Recherche des salles assignées à un cours (SPEC 1).
2. Recherche de la capacité maximale d'une salle (SPEC 2).
3. Recherche des disponibilités d'une salle (SPEC 3).
4. Recherche des salles libres à un créneau (SPEC 4).
5. Recherche des salles par capacité minimale (SPEC 2 étendu).
6. Retour au menu principal : Revient au menu principal.

---

## Détails des Commandes

### Commandes du Menu Principal

#### 1. Faire une recherche
- **Description** : Accède au sous-menu Recherche pour rechercher des informations sur les salles ou cours.
- **Spécification associée** : Accès à SPEC 1, 2, 3, 4 et 2 étendu via le menu Recherche.

#### 2. Visuel taux d'occupation de chaque salle (SPEC 9)
- **Commande** : Tapez `2`.
- **Description** : Génère un graphique représentant le taux d'occupation d'une salle sur une semaine.
- **Exemple** :
    ```rust
    Entrez le nom de la salle : A101
    Taux d'occupation pour la semaine généré.
    ```

#### 3. Générer son emploi du temps en ICalendar (SPEC 6)
- **Commande** : Tapez `3`.
- **Description** : Permet de sélectionner des cours et des groupes pour créer un fichier `.ics` personnalisé.
- **Étapes** :
  1. Choisissez les cours à inclure.
  2. Sélectionnez les groupes associés.
  3. Générez un fichier ICalendar compatible avec les logiciels de calendrier.

#### 4. Vérifier les chevauchements (SPEC 7)
- **Commande** : Tapez `4`.
- **Description** : Vérifie les conflits d'emploi du temps entre cours.
- **Exemple** :
    ```diff
    Chevauchements détectés :
    - Salle B202 : Mathématiques et Physique (09:00 - 10:30)
    ```

#### 5. Classement des salles par capacité (SPEC 8)
- **Commande** : Tapez `5`.
- **Description** : Classe les salles par capacité d'accueil.
- **Exemple** :
    ```yaml
    Classement des salles :
    1. Salle B202 : 100 places
    2. Salle A101 : 50 places
    ```

---

### Commandes du Menu Recherche

#### 1. Recherche des salles assignées à un cours (SPEC 1)
- **Commande** : Tapez `1`.
- **Description** : Retourne les salles assignées à un cours donné.
- **Exemple** :
    ```yaml
    Entrez le nom du cours : Mathématiques
    Salles : A101, B202
    ```

#### 2. Recherche de la capacité maximale d'une salle (SPEC 2)
- **Commande** : Tapez `2`.
- **Description** : Retourne la capacité maximale d'une salle donnée.
- **Exemple** :
    ```yaml
    Entrez le nom de la salle : A101
    Capacité maximale : 50 places
    ```

#### 3. Recherche des disponibilités d'une salle (SPEC 3)
- **Commande** : Tapez `3`.
- **Description** : Affiche les créneaux libres pour une salle.
- **Exemple** :
    ```diff
    Entrez le nom de la salle : A101
    Créneaux disponibles :
    - 08:00 - 09:00
    - 14:00 - 16:00
    ```

#### 4. Recherche des salles libres à un créneau (SPEC 4)
- **Commande** : Tapez `4`.
- **Description** : Retourne les salles disponibles pour un jour et une plage horaire donnée.
- **Exemple** :
    ```yaml
    Entrez le jour : L
    Entrez l'heure de début : 10:00
    Entrez l'heure de fin : 12:00
    Salles libres : A101, C303
    ```

#### 5. Recherche des salles par capacité minimale (SPEC 2 étendu)
- **Commande** : Tapez `5`.
- **Description** : Retourne les salles dont la capacité dépasse une valeur minimale.
- **Exemple** :
    ```yaml
    Entrez la capacité minimale : 60
    Salles disponibles :
    - B202 : 100 places
    ```

---

## Spécifications Techniques
- **Parser** : Lit les fichiers `.cru` pour extraire des données structurées.
- **Organisateur** : Structure les données par cours, créneaux horaires, salles et capacités.
- **Visualisation** : Utilise des graphiques pour représenter les taux d'occupation (SPEC 9).

---

## Dépannage

- **Problème** : Les données ne s'affichent pas correctement.
  - Vérifiez le format du fichier `.cru`.
  - Assurez-vous que le fichier est conforme aux spécifications attendues.

- **Problème** : Les graphiques ne sont pas générés.
  - Assurez-vous que les packages `vega` et `vega-lite` sont installés.

---

## Contributeurs
- **Anaëlle MELO**
- **Icham LECORVAISIER**
- **Florent PERROUX**
- **Karl Mehanna**