# Guide pour les Développeurs

Ce document est destiné aux développeurs souhaitant maintenir ou améliorer le projet **GL02_A24_ERROR303**. Vous y trouverez des informations sur la structure du programme, les dépendances, et les pistes d'évolution à court et moyen terme.

---

## Organisation du Code

### **Structure des Répertoires**
Le projet est organisé comme suit :
```plaintext
├── main.js                 # Point d'entrée principal, initialise l'application
├── parser.js              # Parse et valide les fichiers .cru
├── package.json          # Configuration des dépendances
├── package-lock.json     # Verrouillage des versions des dépendances
├── README.md            # Documentation du projet
├── /sample
│   └── edttotal_clean.cru    # Fichier de données d'exemple
├── /spec
│   └── jasmin_unit_test.spec.js  # Tests unitaires 
│   └── /support
│       └──jasmine.json        # Configuration des tests Jasmine
├── SPEC-1.js      # Affichage des salles d'un cours
├── SPEC-2.js      # Gestion des capacités des salles
├── SPEC-3.js      # Recherche des créneaux libres
├── SPEC-4.js      # Recherche des salles libres
├── SPEC-6.js      # Génération de fichiers iCalendar
├── SPEC-7.js      # Vérification des chevauchements
├── SPEC-8.js      # Classement des salles par capacité
├── SPEC-9.js      # Visualisation du taux d'occupation
├── terminalcommande.js    # Gère l'interface utilisateur en ligne de commande
```

### **Dépendances Clés**

Le projet repose sur les bibliothèques suivantes :

- **Node.js** : Environnement d'exécution JavaScript.
- **npm** : Gestion des dépendances.
- **vega-lite** : Génération de graphiques interactifs.
- **chalk** : Pour styliser les messages de la ligne de commande (couleurs, mise en page).

---

## **Plan de Test Complet**

Une version complète (plan de test) sur Google Drive.

[👉 Lien vers le Plan de Test](https://docs.google.com/document/d/1JuJNWuw2Ulu_-N-5W7PcOnKkgvp5mnVkWkcTzyqm2SM/edit?usp=sharing)


## **Processus de Développement**

### **Ajout de Fonctionnalités**

1. **Identifiez le module concerné** :
   - Les fonctionnalités liées au traitement des fichiers `.cru` doivent être intégrées dans `parser.js`.
   - Les nouvelles commandes utilisateur sont définies dans `main.js` et associées à des modules existants.

2. **Ajoutez une méthode dans le module concerné** :
   - Suivez le format des méthodes existantes pour maintenir la cohérence.
   - Ajoutez des commentaires pour documenter votre méthode.

3. **Testez la fonctionnalité** :
   - Ajoutez des cas de test dans le répertoire `/tests`.
   - Utilisez un framework comme **Mocha** ou **Jest** si nécessaire.

4. **Mettez à jour la documentation** :
   - Modifiez `README.md` et/ou le Wiki du dépôt pour inclure les nouvelles fonctionnalités.

---

## **Tests et Qualité du Code**

### **Écriture de Tests Unitaires**

- Les tests doivent être ajoutés au répertoire `/tests`.  
- Pour exécuter les tests :

    ```bash
    npm test
    ```

### **Linting**

- Assurez-vous que le code respecte les normes en utilisant **ESLint** :

    ```bash
    npm run lint
    ```

---

## **Pistes d'Évolution**

### **À court terme**

- **Optimisation du parsing des fichiers `.cru`** :
  - Réduire le temps d'analyse en améliorant les algorithmes de lecture.

- **Ajout de nouvelles commandes utilisateur** :
  - Exemple : Recherche avancée avec des critères multiples.

- **Amélioration de l'interface CLI** :
  - Ajout de couleurs et de mise en page dynamique avec **chalk**.

### **À moyen terme**

- **Support pour d'autres formats de fichiers** :
  - Ajouter la prise en charge des fichiers `.csv` et `.json`.

- **Développement d'une interface web** :
  - Créer une application web utilisant les mêmes fonctionnalités, avec un backend **Node.js**.

- **Automatisation des tests** :
  - Configurer un pipeline CI/CD pour exécuter automatiquement les tests et le linting lors des commits.

- **Internationalisation** :
  - Permettre la prise en charge de plusieurs langues.

---

## **Dépannage**

### **Problèmes Courants**

- **L'application ne se lance pas** :
  - Vérifiez que **Node.js** est installé correctement.
  - Exécutez `npm install` pour installer les dépendances.

- **Les graphiques ne s'affichent pas** :
  - Assurez-vous que **vega-lite** est installé :

    ```bash
    npm install vega-lite
    ```

- **Données incorrectes dans les résultats** :
  - Vérifiez que les fichiers `.cru` respectent le format attendu.

---

## **Contributeurs**

- **Karl MEHANNA**
- **Cheikh DIOP**
- **Tatiana NOUGWA**

---

## **Ressources**

- [Documentation officielle de Node.js](https://nodejs.org)
- [API Vega-Lite](https://vega.github.io/vega-lite/)
- [Outils CLI avec Chalk](https://github.com/chalk/chalk)



