# Guide du développeur - GIFT Manager

Ce guide est destiné aux développeurs qui auront à maintenir le code source. Il décrit l'organisation du programme ainsi que ses pistes d'évolution à moyen terme.

---

## Table des matières

1. [Architecture du projet](#architecture-du-projet)
2. [Description des modules](#description-des-modules)
3. [Flux de données](#flux-de-données)
4. [Conventions de code](#conventions-de-code)
5. [Tests](#tests)
6. [Scripts npm](#scripts-npm)
7. [Pistes d'évolution](#pistes-dévolution)
8. [Issues connues](#issues-connues)
9. [Contribuer](#contribuer)

---

## Architecture du projet

```
GL02_A25_La_derniere_equipe/
├── src/                        # Code source principal
│   ├── main.js                 # Point d'entrée, menu interactif
│   ├── examManager.js          # CRUD examens
│   ├── questionBank.js         # Parsing GIFT, recherche
│   ├── giftExport.js           # Sérialisation GIFT
│   ├── projectManager.js       # Sauvegarde/chargement JSON
│   ├── examProfiler.js         # Statistiques, comparaison
│   ├── examSimulator.js        # Simulation réponses
│   ├── vcardGenerator.js       # Génération vCard
│   └── utils/
│       ├── io.js               # Lecture/écriture fichiers
│       └── show.js             # Affichage messages (succès/erreur)
├── spec/                       # Tests Jasmine
│   └── parser_spec.js          # Tests du parser GIFT
├── SujetB_data/                # Banque de questions (données sources)
├── out/                        # Fichiers générés (runtime)
│   ├── exams/                  # Examens JSON et GIFT
│   ├── html/                   # Graphiques statistiques
│   └── vcards/                 # Fichiers vCard
├── eslint.config.js            # Configuration ESLint
├── package.json                # Dépendances et scripts
└── README.md                   # Documentation utilisateur
```

### Principe de séparation

Le projet suit une architecture modulaire simple :
- **`main.js`** : Orchestrateur, gère le menu et appelle les autres modules
- **Modules métier** : Chaque fichier a une responsabilité unique
- **`utils/`** : Fonctions utilitaires réutilisables

---

## Description des modules

### `main.js`
Point d'entrée de l'application. Gère la boucle principale du menu interactif avec `inquirer`.

**Variables globales** :
- `exams` : Object contenant tous les examens créés (clé = titre)
- `currentExam` : Référence vers l'examen actif
- `bank` : Banque de questions chargée au démarrage

**Dépendances** : Tous les autres modules

---

### `questionBank.js`
Parsing et gestion de la banque de questions GIFT.

**Fonctions exportées** :
| Fonction | Description |
|----------|-------------|
| `importBank(dirPath)` | Charge tous les fichiers `.gift` d'un répertoire |
| `searchByKeyword(bank, keyword)` | Recherche par mot-clé dans les questions |
| `displayResults(questions)` | Affiche une liste de questions |
| `displayQuestion(bank, id)` | Affiche le détail d'une question |

**Structure d'une question parsée** :
```javascript
{
  id: "EM U5 p37 Reading 2.1",
  type: "multiple_choice",  // | "true_false" | "short_answer" | "matching" | "numeric" | "essay" | "description"
  text: "Énoncé de la question",
  format: "html" | null,
  choices: [...],           // Pour multiple_choice
  answers: [...],           // Pour short_answer
  pairs: [...],             // Pour matching
  answer: true/false,       // Pour true_false
  source: "fichier.gift",
  raw: "..."                // Contenu brut original
}
```

---

### `examManager.js`
Gestion du cycle de vie des examens.

**Fonctions exportées** :
| Fonction | Description |
|----------|-------------|
| `createExam(title)` | Crée un nouvel examen vide |
| `addQuestion(exam, question)` | Ajoute une question (avec vérification doublon) |
| `removeQuestion(exam, id)` | Retire une question par ID |
| `displayExam(exam)` | Affiche le contenu de l'examen |
| `verifExam(exam)` | Valide l'examen (15-20 questions, types valides, pas de doublons) |

**Structure d'un examen** :
```javascript
{
  titre: "Nom de l'examen",
  questions: [/* array de questions */]
}
```

---

### `projectManager.js`
Persistance des examens au format JSON.

**Fonctions exportées** :
| Fonction | Description |
|----------|-------------|
| `saveExam(exam, filename)` | Sauvegarde en JSON dans `./out/exams/` |
| `loadExam(filepath)` | Charge un examen depuis un fichier JSON |

---

### `giftExport.js`
Sérialisation des examens au format GIFT.

**Fonctions exportées** :
| Fonction | Description |
|----------|-------------|
| `examToGift(exam)` | Convertit un examen en string GIFT |
| `saveGift(gift, filename)` | Sauvegarde dans `./out/exams/` |

**Fonctions internes** (une par type de question) :
- `giftTrueFalse(question)`
- `giftNumeric(question)`
- `giftShortAnswer(question)`
- `giftMatching(question)`
- `giftChoices(question)` (multiple choice)
- `giftEssay(question)`

---

### `examProfiler.js`
Analyse statistique et comparaison d'examens.

**Fonctions exportées** :
| Fonction | Description |
|----------|-------------|
| `computeExamProfile(exam)` | Calcule le profil (répartition des types) |
| `saveProfileChart(profile, filename)` | Génère un graphique HTML (Vega-Lite) |
| `compareGift(examPath, corpusPath)` | Compare deux fichiers GIFT |

**Structure d'un profil** :
```javascript
{
  titre: "...",
  total: 18,
  type: { multiple_choice: 5, short_answer: 8, ... },
  pourcentage: { multiple_choice: "27.8%", ... },
  autoCorrection: 12  // Nombre de questions auto-corrigibles
}
```

---

### `examSimulator.js`
Simulation d'une session d'examen avec réponses aléatoires.

**Fonctions exportées** :
| Fonction | Description |
|----------|-------------|
| `examSimulator(exam)` | Génère des réponses aléatoires pour chaque question |
| `summaryExam(exam, answers)` | Affiche le bilan avec correction |

---

### `vcardGenerator.js`
Génération de fichiers vCard 4.0.

**Fonction exportée** :
| Fonction | Description |
|----------|-------------|
| `generateVcard(teacher)` | Génère un fichier `.vcf` dans `./out/vcards/` |

---

## Flux de données

```
┌─────────────────┐
│  SujetB_data/   │  ← Fichiers .gift sources
└────────┬────────┘
         │ importBank()
         ▼
┌─────────────────┐
│      bank       │  ← Questions parsées en mémoire
└────────┬────────┘
         │ addQuestion()
         ▼
┌─────────────────┐
│  currentExam    │  ← Examen en cours d'édition
└────────┬────────┘
         │
    ┌────┴────┬──────────┬──────────┐
    ▼         ▼          ▼          ▼
 saveExam  examToGift  simulate  profile
    │         │          │          │
    ▼         ▼          ▼          ▼
 .json     .gift     console    .html
```

---

## Conventions de code

### Style
- **ESLint** + **Prettier** pour le formatage
- **ES Modules** (`import/export`)
- **Async/await** pour les opérations asynchrones

### Commandes
```bash
npm run format   # Formater le code
npm run lint     # Vérifier les erreurs
```

### Nommage
- `camelCase` pour les fonctions et variables
- Noms de fichiers en `camelCase.js`
- Commentaires en français acceptés

---

## Tests

### Framework
**Jasmine** pour les tests unitaires.

### Lancer les tests
```bash
npm test
```

### Couverture actuelle
- `parser_spec.js` : Tests du parsing GIFT

### Tests manquants (à ajouter)
- `examManager.js` : Tests CRUD examens
- `projectManager.js` : Tests sauvegarde/chargement
- `giftExport.js` : Tests sérialisation
- `examSimulator.js` : Tests simulation
- `vcardGenerator.js` : Tests génération vCard
- `examProfiler.js` : Tests statistiques

---

## Scripts npm

| Script | Commande | Description |
|--------|----------|-------------|
| `start` | `node src/main.js` | Lancer l'application |
| `test` | `jasmine` | Lancer les tests |
| `lint` | `eslint src/` | Vérifier le code |
| `format` | `prettier --write src/` | Formater le code |

---

## Pistes d'évolution

### Court terme (bugs à corriger)

Certaines issues court terme sont corrigées ou en cours de correction. Parmi elles on retrouve notamment :

| Issue | Description | Fichier concerné |
|-------|-------------|------------------|
| #8 | Typo dans message d'erreur verifExam ("maximum: 15" → "maximum: 20") | `examManager.js` |
| #9 | Message incorrect lors de l'ajout de question | `examManager.js` |
| #11 | Ajouter `chalk` aux dépendances explicites | `package.json` |
| #14 | Mode debug optionnel (--debug ou DEBUG=1) | `main.js` |

### Moyen terme (améliorations)

| Priorité | Description | Complexité |
|----------|-------------|------------|
| Haute | Ajouter tests unitaires pour tous les modules | Moyenne |
| Moyenne | Utilisation de commandes au lieu de l'interface | Moyenne |
| Basse | Internationalisation | Basse |


### Architecture future suggérée

1. **Refactoring du parser GIFT** : Le fichier `questionBank.js` est volumineux (~500 lignes). Envisager de le découper en :
   - `parser/giftParser.js` : Parsing pur
   - `parser/questionTypes.js` : Gestion des types
   - `questionBank.js` : Interface de haut niveau


2. **Configuration centralisée** : Les chemins (`./out/exams/`, `./out/html/`) sont hardcodés dans plusieurs fichiers. Créer un fichier `config.js`.

---

## Issues connues

Voir la liste complète sur GitHub : [Issues](https://github.com/malcolm-a/GL02_A25_La_derniere_equipe/issues)

### Bugs critiques
- Aucun connu actuellement

---

## Contribuer

1. Créer une branche : `git checkout -b feature/ma-fonctionnalite`
2. Formater le code : `npm run format`
3. Vérifier les erreurs : `npm run lint`
4. Lancer les tests : `npm test`
5. Créer une Pull Request

### Commits

Le style de commits recommandé est celui des *conventional commits*. La syntaxe est la suivante : 


`catégorie(scope): message`

Par exemple : `feat(api): send an email to the customer when a product is shipped

Les principales catégories sont : 

>`feat` : ajout d'une nouvelle fonctionnalité
>
>`fix` : résolution d'un bug ou d'un problème
>
>`refactor` : refactorisation ou changement qui n'affecte pas la sortie mais l'organisation du code
>
>`style` : changement lié au style ou formatage du code
>
>`docs` : changement lié à la documentation (docs, commentaires, README, etc.)
>
>`test` : développement lié aux tests
>
>`chore` : autres changements (par exemple, modification du fichier .gitignore)

Un exemple bien fourni de ce style de commits est disponible [ici](https://www.conventionalcommits.org/en/v1.0.0/).

---

*Dernière mise à jour : 02/01/2025*
