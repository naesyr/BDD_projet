BDD_projet

Projet du cours XTI107 / Base de données 1 : Concepts de base

Sujet n°1 : Capture The Flag (CTF)

Binôme : (à compléter : noms des membres)

Sommaire
1)Présentation du sujet
2)MCD
3)Choix de modélisation
4)Règles de gestion non exprimables dans le MCD
5)Justification de la 3FN
6)Améliorations apportées
7)Dictionnaire de données
8)Organisation du dépôt

1. Présentation du sujet:
Une association étudiante de cybersécurité souhaite organiser des CTF toute l'année. La base de données doit gérer les participants (joueurs et organisateurs), les équipes, les événements, les épreuves (avec leur flag haché et leurs indices), les soumissions de flags, et permettre de calculer le score et le classement de chaque événement.

2. MCD:
Le MCD a été produit avec Graphviz (notation MERISE : entités en bleu, associations en orange, identifiants soulignés). Le fichier source est Sujet1_CTF/MCD_CTF.gv, le schéma est disponible en MCD_CTF.png et MCD_CTF.svg.

MCD du sujet CTF

Lecture des cardinalités : 0,N = zéro à plusieurs ; 1,N = un à plusieurs ; 0,1 = au plus un ; 1,1 = exactement un. La cardinalité est notée du côté de l'entité, vue depuis l'association.

3. Choix de modélisation:

3.1 Une spécialisation plutôt qu'un attribut « rôle »:
Un participant est soit joueur, soit organisateur, jamais les deux. Un attribut role dans PARTICIPANT serait plus court, mais il ne permettrait pas de garantir par la structure que « un événement est créé par un organisateur » ou que « une équipe est créée par un joueur » : n'importe quel participant pourrait être référencé. Avec une spécialisation exclusive et totale (XT), JOUEUR et ORGANISATEUR portent leurs propres associations, et le type de la clé étrangère impose le bon rôle. Elle évite aussi des associations qui seraient inutilisables pour la moitié des participants.

3.2 SOUMISSION est une entité, pas une association entre JOUEUR et EPREUVE:
Une association N-N entre JOUEUR et EPREUVE est identifiée par le couple (joueur, épreuve) : un joueur ne pourrait l'instancier qu'une seule fois. Or il peut tenter plusieurs fois la même épreuve. Faire de la soumission une entité, avec son propre identifiant, permet de conserver chaque tentative (date et heure, flag proposé, résultat) et d'en avoir autant que nécessaire pour un même couple joueur/épreuve.

3.3 INSCRIPTION est une entité, pas une association EQUIPE–EVENEMENT avec attributs:
L'inscription d'une équipe à un événement est une association N-N à première vue. Mais elle porte aussi une disqualification (date, motif) décidée par un organisateur précis, et c'est à elle que se rattachent les indices débloqués. Une association ne peut pas être reliée à une autre entité (ORGANISATEUR, INDICE) : la transformer en entité permet de relier directement à l'inscription la disqualification et le déblocage d'indices. Cela garantit aussi qu'un déblocage d'indice est toujours fait par une équipe dans un événement où elle est inscrite, et pas par une équipe quelconque. L'unicité du couple (équipe, événement) est alors assurée par une contrainte UNIQUE en partie 2.

3.4 La disqualification est portée par l'association DISQUALIFIER:
La disqualification est optionnelle (cardinalité 0,1 côté INSCRIPTION) : une inscription est disqualifiée au plus une fois. Les deux informations demandées (date et motif) dépendent uniquement de cette inscription ; les mettre sur l'association DISQUALIFIER permet en plus de savoir quel organisateur a pris la décision, ce que l'énoncé n'exige pas mais qui est utile en cas de contestation. Le classement exclut simplement les inscriptions pour lesquelles une disqualification existe.

3.5 L'adhésion à une équipe est une association avec attribut:
APPARTENIR (JOUEUR 0,1 – EQUIPE 1,N) porte date_adhesion : la date n'a de sens que pour le couple joueur/équipe, ni le joueur seul, ni l'équipe seule ne la déterminent. La cardinalité 0,1 côté joueur traduit « une seule équipe à la fois, ou aucune ». Le capitaine est modélisé à part par CREER_EQUIPE (JOUEUR 0,N – EQUIPE 1,1) : l'énoncé dit qu'il est créé par un seul joueur qui en devient le capitaine, donc créateur et capitaine sont la même personne et une seule association suffit.

3.6 Domaine : une entité ; difficulté : un attribut:
Les domaines (Web, Crypto, Forensics…) sont identifiés par un nom unique et peuvent évoluer (nouveau domaine à ajouter, nom à corriger). Une entité DOMAINE évite de répéter le texte dans chaque épreuve : un changement de nom se fait en un seul endroit.
Les niveaux de difficulté sont trois valeurs fixes sans aucune information associée. Une entité n'apporterait rien de plus qu'une contrainte de domaine (facile, moyen, difficile), c'est pourquoi difficulte reste un attribut d'EPREUVE.

3.7 Aucun score ni classement stocké:
Le score d'une équipe (somme des points des épreuves validées moins le coût des indices débloqués) et le classement se déduisent des données existantes. Les stocker créerait une redondance (donnée calculée) à maintenir à chaque soumission et à chaque déblocage, avec un risque d'incohérence. Ils seront obtenus par requête SQL en partie 2. Pour qu'une épreuve ne soit comptée qu'une fois par équipe, la requête prend pour chaque couple (équipe, épreuve) la première soumission valide. Le départage en cas d'égalité utilise la date de cette dernière validation, qui est déjà dans SOUMISSION.

3.8 Pourquoi est_valide est conservé alors qu'il pourrait être recalculé:
En théorie, le résultat se recalcule en comparant le hash du flag proposé avec flag_hash. On le conserve malgré tout parce que l'énoncé le demande et parce qu'il garde l'historique exact même si le flag d'une épreuve est corrigé par la suite, et accélère les requêtes de classement.

3.9 Mots de passe et flags hachés:
mot_de_passe_hash et flag_hash sont des chaînes de longueur fixe (par ex. SHA-256 en hexadécimal : CHAR(64)). Aucune donnée en clair n'est stockée pour ces deux attributs. Le flag_propose d'une soumission est en revanche conservé tel quel, comme demandé dans l'énoncé.

4. Règles de gestion non exprimables dans le MCD:
Certaines règles de l'énoncé ne peuvent pas être représentées par des cardinalités. Elles seront implémentées en partie 2 (contraintes CHECK, UNIQUE, déclencheurs ou requêtes de contrôle).

#	Règle	Traduction prévue
R1	Une équipe compte entre 1 et 5 membres (le min. est vérifié par 1,N)	Déclencheur limitant à 5 adhésions par équipe
R2	Le capitaine fait partie de son équipe	Contrôle : le créateur doit être adhérent de l'équipe (insertion en transaction : équipe puis adhésion)
R3	Pseudo, e-mail, nom d'équipe, nom de domaine uniques	UNIQUE
R4	Une équipe ne s'inscrit qu'une fois à un même événement	UNIQUE (id_equipe, id_evenement) sur INSCRIPTION
R5	La fin d'un événement est postérieure à son début	CHECK (date_heure_fin > date_heure_debut)
R6	La difficulté vaut facile, moyen ou difficile	CHECK (difficulte IN (...))
R7	Un joueur ne soumet que pour un événement où son équipe est inscrite	Déclencheur : l'équipe du joueur doit avoir une INSCRIPTION à l'événement de l'épreuve visée
R8	Un indice n'est débloqué que pour une épreuve de l'événement de l'inscription	Déclencheur ou contrôle de cohérence
R9	Une épreuve est comptée une seule fois par équipe	Requête de score (première validation par équipe et épreuve)
R10	Points et coûts sont positifs	CHECK (points > 0), CHECK (cout_points >= 0)
R11	Un événement a au moins une épreuve (1,N)	Contrôle applicatif à la création
5. Justification de la 3FN

La 1FN est respectée : tous les attributs sont atomiques (pas de liste de membres ni d'indices dans une même colonne) et chaque entité a un identifiant.

La 2FN est respectée : tous les identifiants sont simples (un seul attribut id_...), donc aucun attribut ne peut dépendre d'une partie seulement de l'identifiant.

La 3FN est respectée : dans chaque entité, aucun attribut non-clé ne dépend d'un autre attribut non-clé. Les points qui auraient pu poser problème ont été traités :

le nom du domaine n'est pas copié dans EPREUVE : il dépend de id_domaine, d'où l'entité DOMAINE ;
l'événement d'une épreuve ou d'un indice n'est pas répété : l'événement découle de l'épreuve (CONTENIR), et l'indice dépend de l'épreuve (COMPORTER) ;
le score et le rang (calculables) ne sont stockés nulle part ;
l'équipe d'une soumission n'est pas stockée : elle se déduit du joueur (APPARTENIR) ;
pays ne dépend que du participant : aucune dépendance transitive.
6. Améliorations apportées

Au-delà de l'énoncé, le MCD apporte :

Traçabilité des disqualifications : l'organisateur qui l'a prononcée est enregistré (DISQUALIFIER).
Indices rattachés à l'inscription : un indice est débloqué par une équipe dans le cadre d'un événement précis (DEBLOQUER), avec sa date.
Historique complet des tentatives : chaque soumission est conservée avec sa date exacte, ce qui permet aussi de calculer le départage des égalités.
7. Dictionnaire de données
Entité	Attribut	Type pressenti	Contraintes
PARTICIPANT	id_participant	INT	identifiant
	pseudo	VARCHAR(30)	unique, obligatoire
	email	VARCHAR(100)	unique, obligatoire
	mot_de_passe_hash	CHAR(64)	obligatoire
	date_inscription	DATE / DATETIME	obligatoire
	pays	VARCHAR(50)	facultatif
JOUEUR	(id hérité)		sous-entité XT
ORGANISATEUR	(id hérité)		sous-entité XT
EQUIPE	id_equipe	INT	identifiant
	nom	VARCHAR(50)	unique
INSCRIPTION	id_inscription	INT	identifiant
	date_inscription_evt	DATETIME	obligatoire
EVENEMENT	id_evenement	INT	identifiant
	nom	VARCHAR(100)	obligatoire
	description	TEXT	
	date_heure_debut	DATETIME	
	date_heure_fin	DATETIME	> début
EPREUVE	id_epreuve	INT	identifiant
	titre	VARCHAR(100)	obligatoire
	enonce	TEXT	obligatoire
	difficulte	VARCHAR(10)	facile / moyen / difficile
	points	INT	> 0
	flag_hash	CHAR(64)	obligatoire
DOMAINE	id_domaine	INT	identifiant
	nom	VARCHAR(50)	unique
INDICE	id_indice	INT	identifiant
	texte	TEXT	obligatoire
	cout_points	INT	≥ 0
SOUMISSION	id_soumission	INT	identifiant
	date_heure	DATETIME	obligatoire
	flag_propose	VARCHAR(255)	obligatoire
	est_valide	BOOLEAN	obligatoire

Propriétés portées par des associations : APPARTENIR.date_adhesion, DISQUALIFIER.date_disqualification, DISQUALIFIER.motif, DEBLOQUER.date_deblocage.

8. Organisation du dépôt
BDD_projet/
├── README.md                  ← ce rapport
└── Sujet1_CTF/
    ├── MCD_CTF.png            ← capture du MCD
    ├── MCD_CTF.svg            ← version vectorielle
    ├── MCD_CTF.gv             ← source du MCD (Graphviz)
    └── gen_mcd.py             ← script qui génère le .gv
