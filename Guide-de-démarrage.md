# Guide de démarrage - GIFT Manager

## Table des matières

1. [Installation](#installation)
2. [Lancement de l'application](#lancement-de-lapplication)
3. [Structure du projet](#structure-du-projet)
4. [Fonctionnalités](#fonctionnalités)
   - [Gestion des examens](#gestion-des-examens)
   - [Gestion des questions](#gestion-des-questions)
   - [Export et sauvegarde](#export-et-sauvegarde)
   - [Analyse et simulation](#analyse-et-simulation)
   - [Génération de vCard](#génération-de-vcard)
5. [Formats de fichiers](#formats-de-fichiers)

---

## Installation

### Prérequis
- **Node.js**
- **npm** (inclus avec Node.js)

### Étapes d'installation

1. Cloner le dépôt :
```bash
git clone https://github.com/malcolm-a/GL02_A25_La_derniere_equipe.git
cd GL02_A25_La_derniere_equipe
```

2. Installer les dépendances :
```bash
npm install
```

---

## Lancement de l'application

```bash
npm start
```

L'application démarre en mode interactif. Utilisez les **flèches du clavier** pour naviguer dans le menu et **Entrée** pour sélectionner une option.

---

## Structure du projet

```
GL02_A25_La_derniere_equipe/
├── src/                    # Code source
│   ├── main.js             # Point d'entrée
│   ├── examManager.js      # Gestion des examens
│   ├── questionBank.js     # Parsing et gestion des questions GIFT
│   ├── giftExport.js       # Export au format GIFT
│   ├── projectManager.js   # Sauvegarde/chargement JSON
│   ├── examProfiler.js     # Statistiques et comparaison
│   ├── examSimulator.js    # Simulation d'examen
│   ├── vcardGenerator.js   # Génération de vCard
│   └── utils/              # Utilitaires
├── SujetB_data/            # Banque de questions GIFT (données sources)
├── out/                    # Fichiers générés
│   ├── exams/              # Examens sauvegardés (JSON et GIFT)
│   ├── html/               # Profils statistiques (graphiques)
│   └── vcards/             # Fichiers vCard générés
└── spec/                   # Tests Jasmine
```

---

## Fonctionnalités

### Gestion des examens

#### Créer un examen
1. Sélectionnez **"Créer un examen"**
2. Entrez un titre pour l'examen
3. L'examen est créé (vide) et devient l'examen actif

#### Charger un examen existant
1. Sélectionnez **"Charger un examen"**
2. Choisissez un fichier `.json` dans la liste des examens sauvegardés
3. L'examen chargé devient l'examen actif

#### Sélectionner un examen
Si vous avez créé plusieurs examens dans la session, utilisez **"Sélectionner l'examen"** pour basculer entre eux.

#### Afficher l'examen
Affiche le titre, le nombre de questions et la liste des questions (ID + énoncé) de l'examen actif.

#### Vérifier la validité
Vérifie que l'examen respecte les critères :
- **Minimum 15 questions**
- **Maximum 20 questions**
- **Pas de doublons**
- **Tous les types de questions valides**

---

### Gestion des questions

#### Rechercher une question par mot-clef
1. Sélectionnez **"Rechercher une question par mot-clé"**
2. Entrez un mot-clé (ex: "pattern", "verb", "grammar")
3. Le système affiche toutes les questions dont l'énoncé ou l'ID contient ce mot-clé

#### Afficher une question par ID
1. Sélectionnez **"Afficher une question par ID"**
2. Entrez l'ID exact de la question (ex: `EM U5 p37 Reading 2.1`)
3. Affiche l'énoncé complet, le type et les réponses possibles

> **Astuce** : Les IDs sont visibles dans les fichiers GIFT entre les délimiteurs `::` (ex: `::EM U5 p37 Reading 2.1::`)

#### Ajouter une question à l'examen
1. Sélectionnez **"Ajouter une question à l'examen"**
2. Entrez l'ID de la question à ajouter
3. La question est ajoutée si elle existe dans la banque et n'est pas déjà présente

#### Retirer une question de l'examen
1. Sélectionnez **"Retirer une question de l'examen"**
2. Entrez l'ID de la question à retirer
3. La question est supprimée de l'examen

---

### Export et sauvegarde

#### Sauvegarder l'examen (JSON)
Sauvegarde l'examen au format JSON pour pouvoir le recharger plus tard.
- **Fichier généré** : `out/exams/<nom>.json`
- L'examen doit être valide (15-20 questions, pas de doublons)

#### Exporter en GIFT
Exporte l'examen au format GIFT standard pour import dans Moodle.
- **Fichier généré** : `out/exams/<nom>.gift`
- L'examen doit être valide

---

### Analyse et simulation

#### Simuler l'examen
Simule une session étudiant avec des réponses aléatoires :
- Affiche chaque question et la réponse sélectionnée
- Indique si la réponse est correcte ou non
- Affiche le score final

> **Note** : Les questions de type "essay" et "short_answer" ne peuvent pas être simulées de manière aléatoire et comptent pour 0.5 point.

#### Générer un profil statistique
Génère un graphique HTML montrant la répartition des types de questions.
- **Fichier généré** : `out/html/<nom>.html`
- Ouvrez le fichier dans un navigateur pour voir le graphique (Vega-Lite)

#### Comparer avec un corpus de référence
Compare la distribution des types de questions entre :
- Un examen sauvegardé (fichier `.gift` dans `out/exams/`)
- Un fichier du corpus de référence (`SujetB_data/`)

Affiche :
- Un tableau comparatif avec les pourcentages
- Un histogramme textuel des différences
- L'**indice de divergence L1** (plus il est élevé, plus les profils sont différents)

---

### Génération de vCard

#### Générer un fichier d'identification vCard
Crée un fichier vCard 4.0 pour l'enseignant :

1. Sélectionnez **"Générer un fichier d'identification au format VCard"**
2. Entrez les informations :
   - **Nom** (obligatoire)
   - **Prénom** (obligatoire)
   - **Organisation** (facultatif)
   - **Email** (facultatif)
   - **Téléphone** (facultatif)
3. **Fichier généré** : `out/vcards/<Prénom><Nom>.vcf`

Le fichier peut être importé dans n'importe quelle application de contacts (Apple Contacts, Outlook, etc.).

---

## Formats de fichiers

### Format GIFT
Le format GIFT est un format texte pour les questions d'examen, compatible avec Moodle.

**Types de questions supportés** :
| Type | Description | Exemple |
|------|-------------|---------|
| `multiple_choice` | Choix multiples | `{~a ~b =c ~d}` |
| `true_false` | Vrai/Faux | `{T}` ou `{F}` |
| `short_answer` | Réponse courte | `{=réponse}` |
| `matching` | Appariement | `{=a -> b =c -> d}` |
| `numeric` | Numérique | `{#42}` |
| `essay` | Rédaction | `{}` |
| `description` | Description (pas de réponse) | texte sans accolades |

### Format JSON (projet)
Les examens sauvegardés sont stockés au format JSON avec la structure :
```json
{
  "titre": "Nom de l'examen",
  "questions": [
    {
      "id": "ID unique",
      "type": "multiple_choice",
      "text": "Énoncé de la question",
      "choices": [...]
    }
  ]
}
```

---

## Quitter l'application

Sélectionnez **"Quitter"** dans le menu ou utilisez `Ctrl+C`.
