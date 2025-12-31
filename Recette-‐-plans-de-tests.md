# GL02 – TP\#10

# Cahier de recette & Plan de tests

## Outil de gestion et génération de tests GIFT


## Informations générales

- ### **Auteurs** :   ARIDORY Malcolm   COIFFIN Nina   JORON Paul   PEYRELONGUE Côme   VLASOV Oleksander


- ### **Date** : 10/12/2025

- ### **Type de document** : Cahier de recette / Plan de tests

- ### **Version** : 1.0


# 1\. Introduction

## 1.1 Objectifs des tests

L’objectif de ce plan de tests est de vérifier la conformité fonctionnelle et non-fonctionnelle du logiciel livré avec le cahier des charges (version 1.0 – Sujet B).

# Les tests visent à :


- Vérifier que **toutes les exigences fonctionnelles (SPEC\_1 à SPEC\_10)** sont respectées  
- Valider la **robustesse du système face aux erreurs utilisateur**  
- Tester la **conformité des formats générés** (GIFT, vCard, JSON Projet)  
- Garantir une **utilisation correcte en ligne de commande**

### Stratégie de test

La stratégie repose sur :

- Des **scenarii utilisateurs réalistes**, proches des usages enseignants  
- Des **cas de tests mutualisables**, afin d’optimiser la couverture fonctionnelle  
- Des tests en **conditions normales et dégradées** (données invalides, erreurs)

## 1.2 Environnement de test

Les tests seront réalisés dans l’environnement suivant :

- **Système d’exploitation** :  
    
  - Windows  
  - macOS 


- **Matériel** :  
    
  - CPU : x86\_64 ou ARM  
  - RAM : 16 Go


- **Environnement logiciel** :  
  - Node.js   
  - Encodage par défaut : UTF-8  
  - Exécution uniquement en ligne de commande (CLI)

## 1.3 Résultats des tests

Les résultats seront consignés dans la section **“Résultats de recette”** (dernière page) et prendront la forme :

- Statut du test : Succès / Échec  
- Date d’exécution  
- Observations éventuelles (écarts, bugs, anomalies)


# 2\. Scenarii de tests

## SCN\_1 – Recherche et consultation de questions

**Description**  
Un enseignant souhaite rechercher des questions dans la banque nationale, puis consulter le détail d’une question sélectionnée.

**Exigences couvertes**  
SPEC\_1, SPEC\_2, SPEC\_13

### TEST\_1 – Recherche de questions par mot clé

- **Identifiant** : TEST\_1  
- **Description** :  
  L’utilisateur lance une commande de recherche avec un mot-clé ("capital").  
- **Résultat attendu** :  
  Le système affiche une liste de questions correspondant au mot-clé (ID, titre, type).  
- **Données de test** :  
  Banque contenant au moins 3 questions liées à des capitales.

### TEST\_2 – Recherche sans résultat

- **Identifiant** : TEST\_2  
- **Description** :  
  L’utilisateur recherche un mot-clé inexistant ("xyzabc").  
- **Résultat attendu** :  
  Message : *"Aucune question trouvée pour ces critères"*.  
- **Données de test** :  
  Aucun résultat attendu.

### TEST\_3 – Consultation d’une question existante

- **Identifiant** : TEST\_3  
- **Description** :  
  L’utilisateur consulte une question à partir de son identifiant.  
- **Résultat attendu** :  
  Affichage en console de l’énoncé, type, réponses, commentaires.  
- **Données de test** :  
  Question ID \= Q1

### TEST\_4 – Consultation d’une question inexistante

- **Identifiant** : TEST\_4  
- **Description** :  
  L’utilisateur tente de consulter une question avec un ID invalide.  
- **Résultat attendu** :  
  Message : *"Erreur : aucune question trouvée pour l’identifiant X"*.


## SCN\_2 – Composition et validation d’un examen

**Description**  
L’enseignant compose un examen à partir de la banque de questions et vérifie sa validité.

**Exigences couvertes**  
SPEC\_3, SPEC\_4, SPEC\_10

### TEST\_5 – Création d’un projet d’examen valide

- **Identifiant** : TEST\_5  
- **Description** :  
  Sélection de 18 questions distinctes pour créer un examen.  
- **Résultat attendu** :  
  Message de confirmation : *"18 questions ajoutées à l’examen"*.  
- **Données de test** :  
  Liste de 18 IDs uniques.

### TEST\_6 – Validation d’un examen non conforme

- **Identifiant** : TEST\_6  
- **Description** :  
  Tentative d’export avec seulement 13 questions et des doublons.  
- **Résultat attendu** :  
  Message détaillé indiquant le nombre insuffisant et les doublons détectés.  
- **Données de test** :  
  Projet invalide (13 questions dont 2 identiques).

### TEST\_7 – Sauvegarde et rechargement d’un projet

- **Identifiant** : TEST\_7  
- **Description** :  
  L’utilisateur sauvegarde un projet puis le recharge.  
- **Résultat attendu** :  
  Le projet rechargé est identique au projet initial.  
- **Données de test** :  
  Fichier JSON `project_ok.json`

### TEST\_8 – Ajouter une question à un examen

- **Identifiant** : TEST\_8  
- **Description** :  
  L’utilisateur ajoute une question à l’examen chargé grâce à son ID.  
- **Résultat attendu** :  
  La question est dans l’examen  
- **Données de test** :

	Examen et question

### TEST\_9 – Supprimer une question d’un examen

- **Identifiant** : TEST\_9  
- **Description** :  
  L’utilisateur supprime une question de l’examen chargé grâce à son ID.  
- **Résultat attendu** :  
  La question n’est plus dans l’examen.  
- **Données de test** :

	Examen et question


## SCN\_3 – Génération et vérification des formats

**Description**  
L’enseignant génère les fichiers nécessaires à l’exploitation pédagogique.

**Exigences couvertes**  
SPEC\_5, SPEC\_6, SPEC\_14

### TEST\_10 – Génération d’un fichier GIFT valide

- **Identifiant** : TEST\_10  
- **Description** :  
  Export d’un examen validé au format GIFT.  
- **Résultat attendu** :  
  Fichier `.gift` conforme à la syntaxe définie.  
- **Données de test** :  
  `exam_valid.gift`

### TEST\_11 – Génération d’un fichier vCard conforme

- **Identifiant** : TEST\_11  
- **Description** :  
  Génération d’un fichier vCard avec caractères accentués.  
- **Résultat attendu** :  
  Fichier `.vcf` valide (RFC 6350/6868), encodé UTF-8.  
- **Données de test** :  
  `teacher_ok.vcf`

## 

## SCN\_4 – Simulation et analyse pédagogique

**Description**  
L’enseignant souhaite analyser et simuler un examen.

# 

**Exigences couvertes**  
SPEC\_7, SPEC\_8, SPEC\_9

### TEST\_12 – Simulation d’un examen

- **Identifiant** : TEST\_12  
- **Description** :  
  L’utilisateur simule une session étudiant.  
- **Résultat attendu** :  
  Bilan affiché (score, réponses correctes/incorrectes).  
- **Données de test** :  
  Examen validé de 18 questions.

### TEST\_13 – Génération du profil statistique

- **Identifiant** : TEST\_13  
- **Description** :  
  L’utilisateur génère le profil statistique d’un examen.  
- **Résultat attendu** :  
  Tableau indiquant la répartition des types de questions.  
- **Données de test** :  
  Examen mixte (QCM \+ V/F).

### TEST\_14 – Comparaison avec un corpus de référence

- **Identifiant** : TEST\_14  
- **Description** :  
  Comparaison d’un examen avec deux banques GIFT.  
- **Résultat attendu** :  
  Tableau comparatif \+ indice de divergence affichés.  
- **Données de test** :  
  `bank_1.gift`, `bank_2.gift`

# 3\. Résultats de recette

| ID Test | Date | Statut | Observations |
| :---- | :---- | :---- | :---- |
| TEST\_1 | 10/12/2025 | Succès | / |
| TEST\_2 | 10/12/2025 | Succès |  |
| TEST\_3 | 10/12/2025 | Succès |  |
| TEST\_4 | 10/12/2025 | Succès |  |
| TEST\_5 | 31/12/2025 | Succès | 18 questions ajoutées correctement |
| TEST\_6 | 31/12/2025 | Succès | Nombre insuffisant (13 questions) \+ doublon refusé |
| TEST\_7 | 31/12/2025 | Échec | Ne marche que quand on lance node depuis le répertoire src mais pas depuis la racine du projet |
| TEST\_8 | 10/12/2025 | Succès | / |
| TEST\_9 | 10/12/2025 | Succès | / |
| TEST\_10 |  | Échec | Ne marche que dans le répertoire src |
| TEST\_11 | 10/12/2025 | Succès | Importé avec succès dans Apple Contacts |
| TEST\_12 | 10/12/2025 | Succès | / |
| TEST\_13 | 10/12/2025 | Échec | L’examen a bien été chargé avant, mais la commande pour le profil statistique renvoie une erreur :  `Erreur critique : Error: ENOENT: no such file or directory, open '../html/stat.html' Edit 31/12/2025: marche quand on se place dans le répertoire src pour lancer node` |
| TEST\_14 |  | Échec | Ne marche que dans le répertoire src Aussi, même depuis le répertoire src, l’histogramme est mal aligné |
