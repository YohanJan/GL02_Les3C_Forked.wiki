

Voici un guide détaillé pour les développeurs de l'application **Gestionnaire de Questions GIFT et Examens**, couvrant la structure du code, l'architecture, et les pistes d'évolution.

---

## **Guide du Développeur**

### **Structure du Projet**
La structure actuelle du projet est organisée comme suit :

```
├── data/
│   └── Contient les fichiers de questions au format GIFT.
├── exams/
│   └── Stocke les fichiers d’examens générés.
├── node_modules/
│   └── Répertoire des dépendances installées via npm.
├── spec/support/
│   └── Contient des fichiers de configuration pour les tests.
└── app.js
    └── Fichier principal du programme.
```

### **Architecture**
- **Langage principal** : Node.js
- **Modèle d'architecture** : Modularisé
  - Les fonctionnalités sont divisées en modules réutilisables (gestion des fichiers, interactions utilisateur, analyses).
- **Gestion des fichiers** :
  - Le module `fs` est utilisé pour lire et écrire des fichiers au format GIFT et générer des examens personnalisés.
  - Les fichiers GIFT sont placés dans `data/`, et les examens générés dans `exams/`.

---

### **Fonctionnalités Clés**
1. **Gestion des questions GIFT** :  
   Le programme gère les fichiers GIFT en offrant des options pour lister, rechercher, et organiser les questions.  
   Exemple : Chargement dynamique des fichiers depuis le dossier `data/`.

2. **Création d’examens** :  
   Génération de fichiers d’examen avec un nombre spécifique de questions (15-20 par défaut), en respectant les types de questions définis.

3. **Simulation d’examens** :  
   Lecture et affichage des examens simulés avec des statistiques sur les types de questions.

4. **Comparaison de fichiers** :  
   Histogrammes montrant la répartition des types de questions entre un fichier local et une banque nationale.

---

### **Installation et Configuration**
1. **Prérequis** :
   - Node.js (version >= 14)
   - npm
2. **Installation** :
   ```bash
   git clone <URL_DU_DEPOT>
   cd <NOM_DU_DEPOT>
   npm install
   ```
3. **Structure de Dossiers** :
   - Assurez-vous que `data/` et `exams/` existent.

4. **Lancement** :
   ```bash
   node app.js
   ```

---

### **Évolutions et Améliorations Futures**
#### **Parseur de Questions** :
- **Actuel** : Le parseur ne supporte qu’un format GIFT standard.  
- **Amélioration** : Ajout de la prise en charge de métadonnées avancées et de types de questions complexes (par ex., multi-réponses ou pondérations).

#### **Gestion des Erreurs** :
- Messages d'erreur plus explicites pour des cas spécifiques comme les données GIFT corrompues ou absentes.
- Validation stricte des fichiers d'entrée.

#### **Simulation et Visualisation** :
- Ajout d’outils de simulation avancés (par ex., bilans détaillés des résultats).  
- Utilisation de bibliothèques comme Vega-Lite pour des diagrammes interactifs et visuellement riches.

#### **Interface Utilisateur** :
- **Actuel** : Menu interactif en ligne de commande.  
- **Prochaines étapes** :
  - Développement d’une interface web pour améliorer l’expérience utilisateur.
  - Ajout d’un tableau de bord pour gérer les fichiers et visualiser les statistiques.

#### **Respect des Limites Fonctionnelles** :
- Validation stricte des conditions, comme le nombre de questions sélectionnées pour un test (15-20).

#### **Documentation** :
- Création d’une documentation utilisateur complète, incluant un guide pour les erreurs et une FAQ.

---

### **Dépendances Principales**
- `fs` : Gestion des fichiers (lecture, écriture).
- `readline` : Interaction utilisateur en ligne de commande.
- `path` : Manipulation des chemins de fichiers.

---

### **Prochaines Étapes**
- Intégration des tests unitaires pour garantir la fiabilité des nouvelles fonctionnalités.
- Documentation détaillée pour les développeurs, incluant des cas d’usage spécifiques.

--- 

Ce guide servira de référence pour les développeurs actuels et futurs travaillant sur ce projet, tout en offrant des pistes claires pour son évolution.