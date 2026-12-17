# Projet XTI107 - Bases de données 1 : Concepts de base
## Sujet n°1 : Plateforme Capture The Flag (CTF)
**Membres du groupe :** PAVIE Marie, LE DAUPHIN Ethan, BASTOS Matthias

---

## Sommaire
1. [Présentation du sujet](#1-présentation-du-sujet)
2. [Modèle Conceptuel de Données (MCD)](#2-modèle-conceptuel-de-données-mcd)
3. [Justification des choix de modélisation](#3-justification-des-choix-de-modélisation)
4. [Justification de la 3ème Forme Normale (3FN)](#4-justification-de-la-3ème-forme-normale-3fn)
5. [Règles de gestion non exprimables dans le MCD](#5-règles-de-gestion-non-exprimables-dans-le-mcd)
6. [Améliorations apportées](#6-améliorations-apportées)
7. [Dictionnaire de données](#7-dictionnaire-de-données)
8. [Organisation du dépôt](#8-organisation-du-dépôt)

---

## 1. Présentation du sujet
Une association étudiante de cybersécurité souhaite développer une plateforme web pour organiser des compétitions CTF (Capture The Flag) tout au long de l'année.

La base de données doit gérer :
- Les **participants** (identifiés par un attribut `role` indiquant exclusivement `joueur` ou `organisateur`) ;
- Les **équipes** (1 à 5 joueurs, dirigées par un capitaine) ;
- Les **événements** et leurs **épreuves** (classées par domaine et difficulté, avec flag haché et indices payants en points) ;
- Les **soumissions** de flags et le calcul dynamique des scores et classements.

---

## 2. Modèle Conceptuel de Données (MCD)
 <img width="1305" height="768" alt="image" src="https://github.com/user-attachments/assets/1ae6c477-ccb4-4c24-b0d6-9cc83d7fadf4" />


---

## 3. Justification des choix de modélisation
Conformément aux consignes, voici les raisons qui ont motivé nos choix structurants :

- **Regrouper les rôles dans l'entité `PARTICIPANT` via un attribut `role` plutôt que d'utiliser un héritage :**
  Supprimer les sous-entités `JOUEUR` et `ORGANISATEUR` évite de multiplier les jointures et simplifie considérablement le schéma conceptuel et le futur MLD/MPD en SQL. Comme un participant n'a qu'un seul rôle exclusif (`joueur` ou `organisateur`), un simple attribut contraint (`CHECK`) permet de distinguer les deux profils tout en garantissant l'unicité de l'identifiant, du pseudo et de l'e-mail dans une seule table.

- **Modéliser `SOUMISSION` comme une entité plutôt qu'une association :**
  Une association classique entre `PARTICIPANT` et `EPREUVE` ne permettrait d'enregistrer qu'une seule tentative par couple (participant, épreuve). Transformer `SOUMISSION` en entité avec son propre identifiant (`id_soumission`) permet de conserver l'historique complet de toutes les tentatives (valides ou invalides) d'un même joueur sur une même épreuve.

- **Modéliser `DISQUALIFICATION` comme une entité dédiée :**
  Plutôt que d'alourdir l'association `s_inscrire` avec des attributs souvent nuls (`date_disqualification`, `motif`), isoler la sanction dans une entité `DISQUALIFICATION` reliée à l'équipe, à l'événement et au participant organisateur permet de gérer proprement les disqualifications sans dupliquer l'équipe ou l'événement.

- **Créer une entité `DOMAINE`, mais garder `niveau_difficulte` en attribut :**
  Les domaines (Web, Crypto, Forensics, OSINT...) sont évolutifs. Les isoler dans une entité `DOMAINE` évite la redondance textuelle et facilite l'ajout ou le renommage d'une catégorie. À l'inverse, la difficulté n'a que trois valeurs fixes (`facile`, `moyen`, `difficile`) sans données associées : un simple attribut contraint suffit.

- **Ne pas stocker le score ni le classement :**
  Le score d'une équipe (somme des points des épreuves résolues moins le coût des indices débloqués) et son rang sont des données calculables. Ne pas les stocker évite toute redondance et tout risque d'incohérence lors d'une nouvelle soumission ou d'une disqualification. Ils seront calculés dynamiquement via des requêtes SQL en Partie 2.

- **Conserver le résultat (`resultat`) dans `SOUMISSION` :**
  Bien que l'on puisse théoriquement comparer le hash du flag proposé au `flag_hache` de l'épreuve, stocker le résultat de la tentative permet de figer l'historique (même si le flag d'une épreuve est modifié ultérieurement par un organisateur) et d'accélérer les requêtes de classement.

---

## 4. Justification de la 3ème Forme Normale (3FN)
Notre modèle respecte la 3FN :
- **1FN (Atomicité) :** Tous les attributs sont atomiques (aucune liste de valeurs dans un même champ) et chaque entité possède un identifiant unique.
- **2FN (Dépendance pleine à la clé) :** Toutes les entités disposent d'un identifiant simple (`id_...`). Aucun attribut non-clé ne peut donc dépendre d'une partie seulement de la clé primaire.
- **3FN (Absence de dépendance transitive) :** Aucun attribut non-clé ne dépend d'un autre attribut non-clé :
  - Le nom du domaine est isolé dans `DOMAINE` et ne dépend pas de `EPREUVE`.
  - L'événement d'un indice se déduit via `EPREUVE` et n'est pas dupliqué dans `INDICE`.
  - L'équipe d'un participant lors d'une soumission se déduit via l'association `appartenir` et n'est pas redondante dans `SOUMISSION`.

---

## 5. Règles de gestion non exprimables dans le MCD
Certaines règles métiers (notamment liées à la suppression de l'héritage) ne peuvent pas être traduites par de simples cardinalités et seront implémentées en SQL (Partie 2) via des contraintes (`UNIQUE`, `CHECK`) ou des déclencheurs (`TRIGGER`) :

| Règle | Description | Implémentation prévue (SQL) |
| :--- | :--- | :--- |
| **R1** | Une équipe compte entre 1 et 5 membres. | `TRIGGER` vérifiant le nombre de membres avant insertion. |
| **R2** | Le capitaine fait obligatoirement partie de l'équipe qu'il crée. | Transaction SQL insérant l'équipe puis l'adhésion du capitaine. |
| **R3** | `pseudo`, `email`, `nom_equipe` et `nom_domaine` sont uniques. | Contraintes `UNIQUE`. |
| **R4** | Une équipe ne peut s'inscrire qu'une fois à un même événement. | Contrainte `UNIQUE (id_equipe, id_evenement)`. |
| **R5** | La date de fin d'un événement est postérieure à sa date de début. | `CHECK (date_heure_fin > date_heure_debut)`. |
| **R6** | La difficulté vaut uniquement `facile`, `moyen` ou `difficile`. | `CHECK (niveau_difficulte IN ('facile', 'moyen', 'difficile'))`. |
| **R7** | Un joueur ne soumet que pour un événement où son équipe est inscrite. | `TRIGGER` de contrôle avant insertion dans `SOUMISSION`. |
| **R8** | Une épreuve n'est comptabilisée qu'une fois par équipe. | Requête SQL (prise en compte de la 1ère validation par équipe/épreuve). |
| **R9** | Le `role` d'un participant vaut uniquement `joueur` ou `organisateur`. | `CHECK (role IN ('joueur', 'organisateur'))`. |
| **R10** | Seul un `organisateur` peut créer un événement, une épreuve ou disqualifier une équipe. | `TRIGGER` vérifiant `role = 'organisateur'` sur les opérations concernées. |
| **R11** | Seul un `joueur` peut créer/rejoindre une équipe ou effectuer une soumission. | `TRIGGER` vérifiant `role = 'joueur'` sur les opérations concernées. |

---

## 6. Améliorations apportées
Pour enrichir les fonctionnalités de la plateforme au-delà du strict minimum demandé :
- **Traçabilité des disqualifications :** Enregistrement du participant (organisateur) à l'origine de la sanction pour assurer un suivi administratif en cas de litige.
- **Horodatage précis des soumissions :** Conservation de la date et de l'heure exactes de chaque tentative afin de départager automatiquement les équipes ex æquo (celle ayant atteint son score en premier l'emporte).

---

## 7. Dictionnaire de données

### Entités

| Entité | Attribut | Type SQL pressenti | Contraintes / Remarques |
| :--- | :--- | :--- | :--- |
| **PARTICIPANT** | `id_participant` | `INT` | Identifiant (Clé primaire) |
| | `pseudo` | `VARCHAR(30)` | Unique, obligatoire |
| | `email` | `VARCHAR(100)` | Unique, obligatoire |
| | `mdp_hache` | `CHAR(64)` | Obligatoire (empreinte SHA-256) |
| | `date_inscription` | `DATETIME` | Obligatoire |
| | `pays` | `VARCHAR(50)` | Facultatif |
| | `role` | `VARCHAR(15)` | Obligatoire (`'joueur'` ou `'organisateur'`) |
| **EQUIPE** | `id_equipe` | `INT` | Identifiant (Clé primaire) |
| | `nom_equipe` | `VARCHAR(50)` | Unique, obligatoire |
| **EVENEMENT** | `id_evenement` | `INT` | Identifiant (Clé primaire) |
| | `nom_evenement` | `VARCHAR(100)` | Obligatoire |
| | `description` | `TEXT` | Facultatif |
| | `date_heure_debut` | `DATETIME` | Obligatoire |
| | `date_heure_fin` | `DATETIME` | Obligatoire (`> date_heure_debut`) |
| **EPREUVE** | `id_epreuve` | `INT` | Identifiant (Clé primaire) |
| | `titre_epreuve` | `VARCHAR(100)` | Obligatoire |
| | `enonce` | `TEXT` | Obligatoire |
| | `niveau_difficulte` | `VARCHAR(15)` | `'facile'`, `'moyen'` ou `'difficile'` |
| | `points` | `INT` | Obligatoire (`> 0`) |
| | `flag_hache` | `CHAR(64)` | Obligatoire (empreinte SHA-256) |
| **DOMAINE** | `id_domaine` | `INT` | Identifiant (Clé primaire) |
| | `nom_domaine` | `VARCHAR(50)` | Unique, obligatoire |
| **INDICE** | `id_indice` | `INT` | Identifiant (Clé primaire) |
| | `texte_indice` | `TEXT` | Obligatoire |
| | `cout_points` | `INT` | Obligatoire (`>= 0`) |
| **SOUMISSION** | `id_soumission` | `INT` | Identifiant (Clé primaire) |
| | `date_heure_soumission` | `DATETIME` | Obligatoire |
| | `flag_propose` | `VARCHAR(255)` | Obligatoire |
| | `resultat` | `BOOLEAN` | Obligatoire (valide / invalide) |
| **DISQUALIFICATION** | `id_disqualification` | `INT` | Identifiant (Clé primaire) |
| | `date_disqualification` | `DATETIME` | Obligatoire |
| | `motif` | `TEXT` | Obligatoire |

### Attributs portés par des associations

| Association | Attribut | Type SQL pressenti | Contraintes / Remarques |
| :--- | :--- | :--- | :--- |
| **appartenir** | `date_rejoint` | `DATETIME` | Obligatoire (date d'entrée du participant dans l'équipe) |
| **s_inscrire** | `date_inscription` | `DATETIME` | Obligatoire (date d'inscription de l'équipe à l'événement) |
| **debloquer** | `date_deblocage` | `DATETIME` | Obligatoire (date de déblocage de l'indice par l'équipe) |

---

## 8. Organisation du dépôt
- `README.md` : Rapport du projet (présentation, justifications, 3FN, dictionnaire de données).
- `mcd/` : Fichier source Looping (`.loo`) et export image du MCD.
