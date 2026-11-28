# Manuel d'utilisation — WildArc

## Présentation

WildArc est une application Android conçue comme compagnon de travail pour les soudeurs, chaudronniers, monteurs et techniciens en tuyauterie. Elle rassemble des réglages de départ, des références techniques, des calculs d'atelier, des patrons, un carnet personnel, des pièces 3D, des certifications et des outils de traçabilité.

> **Avertissement important** : les valeurs proposées sont des références de départ, pas des procédures qualifiées. Pour une soudure réglementée, utilisez toujours la DMOS/WPDS, la fiche technique du fabricant, les normes en vigueur et les consignes du surveillant qualifié. Portez les EPI appropriés et assurez une ventilation suffisante.

## Sommaire

1. [Premier démarrage](#1-premier-démarrage)
2. [Comprendre l'accueil](#2-comprendre-laccueil)
3. [Navigation et recherche](#3-navigation-et-recherche)
4. [Paramètres de soudage](#4-paramètres-de-soudage)
5. [Guide du soudeur](#5-guide-du-soudeur)
6. [Outils de calculs](#6-outils-de-calculs)
7. [Conversions](#7-conversions)
8. [Pièces 3D et codes QR](#8-pièces-3d-et-codes-qr)
9. [Carnet de soudure](#9-carnet-de-soudure)
10. [Réglages de l'application](#10-réglages-de-lapplication)
11. [Sauvegarde et restauration](#11-sauvegarde-et-restauration)
12. [Sécurité et limites](#12-sécurité-et-limites)
13. [Dépannage](#13-dépannage)

---

## 1. Premier démarrage

Au premier lancement, l'application affiche un écran de bienvenue présentant quatre fonctions utiles :

- modifier les tuiles de l'accueil;
- activer le « mode gants »;
- rechercher rapidement un outil;
- sauvegarder les données personnelles.

Touchez **Commencer** pour ouvrir l'accueil.

Cet écran peut être consulté à nouveau dans **Réglages de l'appli → Aide → Revoir l'écran de bienvenue**.

<p align="center">
  <img src="Resources/Images/logo_joker.png" alt="Logo WildArc" width="140">
</p>

---

## 2. Comprendre l'accueil

### 2.1 Haut de l'écran

Depuis le haut de l'accueil, vous avez accès à :

| Élément | Action |
|---|---|
| ☰ | Ouvre le menu latéral avec toutes les sections principales. |
| Logo WildArc | Identité de l'application. |
| 🔍 | Recherche globale dans les outils et le glossaire. |
| ⚙ | Ouvre les réglages de l'application. |

### 2.2 Bouton rouge « Scanner plan / voir en 3D »

Ce bouton ouvre directement la bibliothèque des pièces 3D avec la caméra activée.

- Autorisez l'accès à la caméra si Android le demande.
- Visez le code QR du plan ou du bon de travail.
- Utilisez **Lampe** pour activer ou désactiver la lumière.
- Si le code est associé à une pièce déjà enregistrée, celle-ci s'ouvre immédiatement.
- Si le code est inconnu, choisissez une pièce sur le téléphone pour l'associer au code.
- Si le code contient une adresse Internet vers un fichier 3D reconnu, l'application propose de le télécharger.

### 2.3 Tuiles principales

Par défaut, l'accueil présente dix tuiles :

- Paramètres soudage
- Préchauffage CSA W59
- Étuve et électrodes
- Convertisseur
- Calculs et tracé
- Apport de chaleur
- Décodeur d'électrodes
- Dépannage Défauts
- Symboles de soudage
- Guide du soudeur

Touchez une tuile pour ouvrir l'outil. Les outils les plus récemment ouverts apparaissent dans la rangée **RÉCENTS**, si cette option est activée.

### 2.4 Modifier l'accueil

1. Maintenez le doigt appuyé sur une tuile.
2. Le mode édition s'affiche avec un badge ✎.
3. Touchez une tuile pour :
   - la remplacer par un autre outil;
   - l'échanger avec une tuile déjà affichée;
   - la retirer de l'accueil.
4. Touchez **Ajouter une tuile** pour afficher un outil masqué.
5. Touchez **Enregistrer** pour conserver la disposition, ou **Annuler** pour abandonner les modifications.

La même configuration peut être réalisée en détail dans **Réglages de l'appli → Accueil** : activation individuelle des tuiles, ordre avec les boutons ▲ et ▼, ou retour aux valeurs par défaut.

### 2.5 Barre du bas

La barre inférieure contient trois raccourcis permanents :

- **Certifications** : cartes, qualifications et rappels;
- **Carnet** : machines, setups, favoris, traçabilité, croquis;
- **Favoris** : réglages de soudage enregistrés.

---

## 3. Navigation et recherche

### Menu latéral

Depuis ☰, les sections disponibles sont :

- Accueil
- Réglages de l'appli
- Dépannage de poste
- Guide du soudeur
- Mon Carnet
- Outils de calculs
- Outils de conversions
- Pièces 3D
- Paramètres de soudage
- Recherche
- Glossaire
- À propos

Glissez depuis le bord gauche de l'écran ou touchez ☰ pour ouvrir le menu.

### Recherche globale

Touchez 🔍 puis saisissez un ou plusieurs mots.

Exemples :

- `préchauffage`
- `tube`
- `filetage`
- `cale`
- `E7018`
- `porosité`
- `bride`
- `soudure`

La recherche répond aux outils dont le titre, la description ou les mots-clés correspondent. Les termes du glossaire peuvent aussi apparaître sous la section **Glossaire**. Si aucune correspondance n'est trouvée, simplifiez ou raccourcissez le mot recherché.

Sans texte dans la barre, la page affiche les outils récents.

<p align="center">
  <img src="Resources/Images/ic_glossary_l.svg" alt="Recherche et glossaire" width="80">
  <img src="Resources/Images/ic_book_l.svg" alt="Guide" width="80">
  <img src="Resources/Images/ic_wrench_l.svg" alt="Outils" width="80">
</p>

---

## 4. Paramètres de soudage

Ouvrez **Paramètres de soudage** depuis le menu ou la tuile correspondante.

### 4.1 Sélection des unités

Choisissez :

- **Métrique (mm)**;
- **Impérial (pouces)**.

Le choix est mémorisé et utilisé ensuite dans les écrans concernés. Les diamètres et épaisseurs peuvent être affichés avec leur équivalence dans les deux systèmes.

### 4.2 Ordre de configuration

La page utilise une sélection en cascade :

1. Procédé;
2. Métal de base;
3. Métal d'apport;
4. Diamètre;
5. Gaz de protection, si applicable;
6. Épaisseur;
7. Position de soudage.

Modifier une sélection en recalculera les options dépendantes.

### 4.3 Procédés disponibles

| Procédé | Utilisation |
|---|---|
| MIG | Fil plein avec gaz inerte. |
| MAG | Fil plein avec gaz actif. |
| TIG | Électrode tungstène. Peut fonctionner avec ou sans métal d'apport selon l'option choisie. |
| SMAW | Électrode enrobée. Aucun gaz externe. |
| FCAW | Fil fourré : avec gaz ou autoprotégé selon le fil. |
| Metal Core | Fil à âme métallique, généralement avec gaz. |

La distinction MIG/MAG vient surtout du gaz : un gaz inerte correspond généralement au MIG, un gaz actif au MAG.

### 4.4 Métaux de base

- Acier doux;
- Acier inoxydable;
- Aluminium;
- Cuivre / bronze.

La disponibilité dépend du procédé. Par exemple, SMAW est limité à l'acier et à l'inox dans cette page.

### 4.5 Métaux d'apport

Les choix comprennent notamment :

- fils ER70S-2, ER70S-3, ER70S-6, ER80S-D2;
- fils inox ER308L, ER309L, ER316L, ER2209;
- fils aluminium ER4043, ER4047, ER5356, ER5183, ER5556;
- fils cuivre et bronze ERCu, ERCuSi-A, ERCuAl-A2;
- baguettes TIG correspondantes;
- électrodes E6010, E6011, E6013, E7014, E7018;
- électrodes inox E308L-16, E309L-16, E316L-16;
- fils fourrés E71T-1, E71T-11, E71T-GS;
- fils fourrés inox E308LT1-1, E309LT1-1, E316LT1-1;
- Metal Core E70C-6M et E80C-Ni1.

Pour TIG, **Sans métal d'apport** peut être sélectionné.

### 4.6 Diamètres

Les diamètres proposés sont spécifiques au métal d'apport. Une liste vide n'est pas proposée pour SMAW/FCAW/Metal Core, puisqu'ils ont tous des diamètres disponibles. Le défaut est choisi près du diamètre courant :

- SMAW : environ 3,2 mm;
- TIG : environ 1,6 mm;
- FCAW/Metal Core : environ 1,2 mm;
- fils MIG/MAG : selon les valeurs disponibles.

### 4.7 Gaz de protection

Le champ disparaît pour :

- SMAW;
- FCAW avec fil autoprotégé;
- toute option déclarée sans gaz.

Les gaz disponibles dépendent du procédé et du métal. Ils comprennent notamment :

- argon 100 %;
- mélanges argon/hélium;
- C25, C18, C10;
- CO₂ pur;
- Ar + O₂;
- trimix;
- mélanges argon/hydrogène pour l'inox seulement;
- hélium pur pour certains cas cuivreux.

Ne choisissez jamais un mélange contenant hydrogène pour l'acier ou l'aluminium.

### 4.8 Épaisseur

La liste est limitée selon le procédé et les unités. Le choix initial est l'épaisseur proche de 3 mm ou de 1/8 po.

### 4.9 Positions

- À plat — PA;
- Horizontale — PC;
- Verticale montante — PF;
- Corniche / plafond — PE.

### 4.10 Résultat proposé

La carte affiche :

- titre du procédé ou du réglage;
- tension;
- ampérage;
- vitesse de fil;
- diamètre;
- gaz;
- épaisseur;
- position;
- avertissements éventuels;
- conseils spécifiques au métal d'apport ou au métal de base.

### 4.11 Ajouter aux favoris

Sous un résultat, touchez **☆ Ajouter aux favoris**.

1. Saisissez un nom court.
2. Touchez **Enregistrer**.
3. Le favori garde toutes les sélections : procédé, métal, métal d'apport, diamètre, gaz, épaisseur et position.

Dans **Favoris** :

- **Ouvrir** recharge entièrement l'écran des réglages;
- **Supprimer** retire le favori après confirmation.

---

## 5. Guide du soudeur

Le guide du soudeur rassemble les références avant le travail, pendant la lecture des plans, pour la procédure et pour le contrôle.

<p align="center">
  <img src="Resources/Images/joint_anatomy.svg" alt="Anatomie d'un joint" width="220">
  <img src="Resources/Images/pos_1g.svg" alt="Position 1G" width="150">
  <img src="Resources/Images/sym_welding_guide.svg" alt="Guide des symboles de soudage" width="220">
</p>

### 5.1 Charte de préchauffage

Permet d'estimer une température de préchauffage selon :

- la nuance;
- l'épaisseur;
- la méthode de calcul;
- l'hydrogène diffusible;
- la teneur en carbone ou l'équivalent carbone;
- l'apport de chaleur.

L'outil peut recevoir la valeur calculée dans **Apport de chaleur**. La méthode est basée sur la méthode B d'EN 1011-2. Elle reste une estimation et non une qualification de procédure.

### 5.2 Préchauffage de référence

Propose des tableaux selon :

- l'acier de construction;
- les nuances à haute résistance;
- l'acier inoxydable;
- l'aluminium;
- le cuivre et ses alliages;
- la température ambiante;
- l'épaisseur.

Il permet aussi de choisir une température cible ou une règle simplifiée, puis indique la température à atteindre.

### 5.3 Étuve et électrodes

Sélectionnez le type d'électrode pour consulter :

- le rangement;
- l'exposition maximale à l'air;
- les températures et durées de reconditionnement;
- les notes pratiques;
- l'équivalence des désignations.

Le **minuteur d'exposition** peut démarrer ou s'arrêter. Il conserve son heure de départ dans les préférences et continue à compter si l'application est quittée. Il ne déclenche pas d'alarme sonore : il indique visuellement quand la limite approche ou est dépassée.

### 5.4 Apport de chaleur

Saisissez :

- procédé;
- voltage;
- ampérage;
- vitesse de déplacement;
- unité de vitesse : mm/min ou po/min;
- rendement, selon le procédé;
- épaisseur;
- nombre de passes;
- temps d'arc facultatif.

L'application calcule l'apport en kJ/mm et peut l'envoyer à la charte de préchauffage.

### 5.5 Décodeur d'électrodes

Décode les désignations courantes, par exemple :

- E4918;
- E7018;
- ER70S-6;
- E308L-16;
- classifications fil fourré, TIG ou métal core.

Il décrit le sens des lettres et chiffres, le type de métal d'apport, les caractéristiques mécaniques, le type de revêtement ou de gaz, et les positions éventuelles.

### 5.6 Symboles de soudage

Comprend :

- lecture d'une flèche et d'une ligne de référence;
- symbole avant/après la ligne;
- côtés flèche et opposé;
- cordons bout à bout;
- soudures d'angle;
- dimensions, longeurs, jeux;
- symboles de surface, champs, tout autour;
- repères graphiques AWS/CSA et autres conventions.

### 5.7 Calculateur de qualification

Estime ce que couvre un essai de soudeur selon les règles fournies par l'application : procédé, matériau, position, épaisseur, diamètre ou type d'assemblage.

Cette aide ne remplace pas la qualification officielle CWB ou ASME et ne doit pas être utilisée pour déclarer une portée de qualification.

### 5.8 Lire une DMOS / WPDS

Présente :

- les champs essentiels d'une DMOS/WPDS;
- les variables essentielles;
- les variables supplémentaires;
- les éléments à vérifier avant soudage;
- une liste de contrôle utilisable sur chantier.

### 5.9 Positions de soudage

Regroupe les positions :

- filet : 1F à 4F;
- bout à bout : 1G à 6G.

Chaque fiche peut contenir un schéma, le code ISO 6947, la position et les équivalences de qualification.

<p align="center">
  <img src="Resources/Images/pos_2f.svg" alt="Position 2F" width="150">
  <img src="Resources/Images/pos_3g.svg" alt="Position 3G" width="150">
  <img src="Resources/Images/pos_6g.svg" alt="Position 6G" width="150">
</p>

### 5.10 Joints et préparations de bords

Montre :

- joint bout à bout;
- joint en T;
- joint d'angle;
- joint en recouvrement;
- joints en V, U, J, K, X et biseau;
- anatomie du joint;
- jeu à la racine;
- talon, chanfrein et angles;
- zones de gorge pour les cordons d'angle.

<p align="center">
  <img src="Resources/Images/joint_v.svg" alt="Joint en V" width="170">
  <img src="Resources/Images/joint_u.svg" alt="Joint en U" width="170">
  <img src="Resources/Images/joint_x.svg" alt="Joint en X" width="170">
</p>

### 5.11 Métaux dissemblables

Présente les compatibilités courantes et les précautions pour les mélanges :

- acier-inox;
- acier-aluminium;
- acier-cuivre;
- inox-aluminium;
- inox-cuivre;
- aluminium-cuivre.

Recommande l'emploi du métal d'apport approprié et signale les risques de dilution, de fissuration ou de corrosion galvanique.

### 5.12 Normes et références

Les sections disponibles servent de résumés et de points d'entrée vers :

- CSA W47.1;
- CSA W59;
- CSA W48;
- ASME/AWS selon les pages disponibles;
- fiches techniques des fabricants;
- autres références techniques incluses dans l'application.

Toujours consulter l'édition officielle en vigueur pour une décision réglementaire.

### 5.13 Défauts de soudure

Chaque défaut contient :

- l'aspect observé;
- les causes possibles;
- les remèdes;
- les précautions préventives.

Exemples : porosité, fissures, manque de fusion, manque de pénétration, caniveaux, sous-coupe, inclusions, scories, projections, distorsion, chevauchement et brûlure.

---

## 6. Outils de calculs

Ouvrez **Outils de calculs** depuis le menu ou l'accueil.

Les pages affichent les unités choisies et mémorisent l'unité principale lorsqu'elles en disposent.

### 6.1 Circonférence et diamètre

Calcule :

- circonférence à partir du diamètre;
- diamètre à partir de la circonférence;
- rayon;
- diamètre intérieur à partir du diamètre extérieur et de l'épaisseur;
- diamètre moyen;
- épaisseur de paroi;
- conversions mm/pouces.

### 6.2 Degrés, arcs et divisions

Permet de calculer :

- valeur d'un degré sur une circonférence;
- longueur d'arc;
- corde;
- flèche;
- division égale d'un cercle ou d'une circonférence;
- repères réguliers pour traçage.

### 6.3 Comparer deux circonférences

Compare deux tubes ou pièces :

- différence de circonférence;
- différence de diamètre;
- écart en degrés;
- ajustement suggéré.

### 6.4 Coupe d'onglet — coude

Permet de définir :

- diamètre du tube;
- angle total ou angle de coupe;
- nombre de segments;
- épaisseur;
- longueur des segments;
- angles à reporter.

La page peut produire un gabarit de traçage autour du tube et un aperçu 3D.

### 6.5 Intersection de deux tubes

Crée les données pour une embranchure ou une gueule de loup :

- diamètre principal;
- diamètre secondaire;
- angle d'intersection;
- décalage;
- épaisseur;
- courbe de découpe;
- gabarit;
- aperçu 3D.

### 6.6 Schedule de tuyauterie

Sélectionnez :

- matériau;
- diamètre nominal NPS;
- schedule;
- unité.

La page indique l'épaisseur de paroi, les diamètres intérieur et extérieur, ainsi que le poids du tube.

### 6.7 Patrons de chaudronnerie

Les patrons utilisent les éléments suivants :

- saisie des dimensions;
- sélection millimétrique ou impériale;
- aperçu 2D;
- aperçu 3D;
- export DXF;
- impression à l'échelle 1:1;
- impression répartie sur plusieurs feuilles si nécessaire;
- choix du papier et de l'orientation.

#### Transition carré-à-rond

Permet les formes centrées ou excentrées : hottes, trémies, bouches de ventilation. Calcule les vraies longueurs par triangulation.

#### Cône / tronc de cône

Permet les réducteurs, entonnoirs et cônes tronqués. Saisissez les diamètres ou rayons, la hauteur et l'épaisseur utile si l'application la prévoit.

#### Piquage / gueule de loup

Permet un tube droit ou oblique, centré ou décalé, sur un autre tube. Fournit les courbes de découpe et les repères tous les 15° ou 30° selon l'outil.

#### Coude à sections

Permet de définir l'angle, le rayon et le nombre de viroles ou sections. La page affiche les angles de coupe, les hauteurs et les détails du patron.

<p align="center">
  <img src="Resources/Images/ic_square_l.svg" alt="Patrons métalliques" width="90">
  <img src="Resources/Images/ic_cube_l.svg" alt="Aperçu 3D" width="90">
  <img src="Resources/Images/ic_schedule_l.svg" alt="Schedules de tuyauterie" width="90">
</p>

### 6.8 Consommation et coût d'un joint

Calcule ou estime :

- métal déposé;
- nombre d'électrodes;
- poids de fil;
- gaz consommé;
- temps d'arc;
- rendement;
- coût du métal;
- coût du gaz;
- coût total du joint.

Saisissez les sections du joint, sa longueur, le nombre de passes, le rendement et les prix unitaires si vous souhaitez obtenir un coût.

### 6.9 Poids des métaux

Calcule le poids de :

- plaques;
- barres;
- tubes;
- cornières;
- profilés disponibles;
- acier;
- inox;
- aluminium;
- cuivre;
- laiton.

Renseignez les dimensions, l'unité et la forme du matériau.

### 6.10 Fibre neutre et pliage

Propose :

- facteur K;
- angle de pliage;
- rayon intérieur;
- épaisseur;
- allongement;
- déduction;
- longueur développée;
- arc ou longueur d'un tube cintré.

### 6.11 Cale et bridage

Permet de calculer une cale de précambrage pour :

- joint en T;
- bout à bout;
- coin extérieur;
- chevauchement;
- joint sur chant.

Saisissez :

- largeur ou semelle;
- épaisseur;
- corde ou cordon;
- matériau;
- procédé;
- soudage d'un ou des deux côtés.

L'outil calcule une cale indicative, garde une fiche imprimable et peut partager un schéma en PDF ou image selon les options disponibles.

> Validez les résultats sur une pièce d'essai ou avec la séquence de travail approuvée.

### 6.12 Redressage thermique

Aide à planifier :

- zones de chauffe;
- point chaud;
- température cible;
- buse et distance;
- nombre de passes;
- séquence des chaudes;
- profilé ou forme à redresser.

L'application produit une fiche détaillée et un PDF de redressage. Cette procédure comporte des risques thermiques; elle doit être autorisée et contrôlée par une méthode appropriée.

### 6.13 Niveau numérique

Transforme le téléphone en niveau à bulle.

Modes :

- à plat avec l'écran vers le haut;
- à la verticale contre la pièce.

Fonctions :

- angle en degrés;
- pente mm/m;
- pente po/pi;
- mise à zéro sur une surface;
- effacement du zéro;
- inversion du sens;
- gel de la valeur;
- mesure de tangage et de roulis.

La précision dépend du capteur du téléphone. Elle n'est pas suffisante pour un contrôle dimensionnel exigeant.

### 6.14 Dilatation et retrait

Permet d'estimer :

- dilatation linéaire d'une pièce;
- retrait d'un joint bout à bout;
- variation de longueur selon la température;
- coefficient thermique selon le matériau disponible.

---

## 7. Conversions

Ouvrez **Outils de Conversions** depuis le menu ou l'accueil.

### 7.1 Convertisseurs

Conversions disponibles :

- pouces ↔ millimètres;
- °C ↔ °F;
- L/min ↔ pi³/h;
- m/min ↔ po/min;
- psi ↔ bar;
- ksi ↔ MPa;
- livres ↔ kilogrammes.

Saisissez une valeur dans un champ pour mettre à jour les unités liées.

### 7.2 Fractions de pouce → millimètres

Table allant de 1/64 po à 1 po, avec :

- fraction;
- décimal en pouces;
- millimètres.

### 7.3 Calibres de tôle d'acier

Table des calibres courants avec :

- calibre;
- épaisseur en pouces;
- épaisseur en millimètres.

Le nom du calibre ne garantit pas une norme universelle : vérifiez aussi l'épaisseur mesurée.

### 7.4 Diamètres de fil et d'électrode

Table couvrant les désignations courantes de 0,023 po à 3/16 po.

Elle indique :

- la désignation impériale;
- le diamètre exact en mm;
- le diamètre métrique courant arrondi.

### 7.5 Tarauds et mèches

Deux sens de calcul :

- trouver la bonne mèche pour un taraud;
- trouver le taraud correspondant à un trou déjà percé.

Formats pris en charge dans la page :

- métrique;
- UNC;
- UNF;
- NPT.

### 7.6 Guide des brides

Le guide contient :

- brides plates;
- brides à collerette longue;
- brides soudées bout à bout;
- brides à emboîtement;
- brides à recouvrement;
- brides aveugles;
- connexions à emboîtement.

Il explique aussi les marquages ASME, CSA, EN, B16.5, B16.47, B51, classe, PN, DN, NPS, matériau et traçabilité.

### 7.7 Symboles tuyauterie

Liste les symboles utilisés en tuyauterie :

- robinets;
- vannes;
- clapets;
- détendeurs;
- PSV;
- réducteurs;
- orifices;
- filtres;
- pièges;
- brides;
- instruments;
- types de conduite.

<p align="center">
  <img src="Resources/Images/sym_valve_gate.svg" alt="Symbole vanne" width="130">
  <img src="Resources/Images/sym_valve_globe.svg" alt="Symbole clapet/vanne globe" width="130">
  <img src="Resources/Images/sym_valve_check.svg" alt="Symbole clapet anti-retour" width="130">
</p>

---

## 8. Pièces 3D et codes QR

Ouvrez **Pièces 3D** depuis le menu, l'accueil ou le bouton rouge.

### 8.1 Ouvrir un fichier local

Formats pris en charge :

- STEP;
- IGES;
- STL;
- OBJ;
- PLY;
- GLB.

Touchez **Ouvrir un fichier 3D** puis choisissez le fichier. Les formats CAD propriétaires, comme les fichiers natifs Inventor ou SolidWorks, doivent être exportés en STEP avant l'import.

Une pièce importée est :

- copiée dans les données privées de l'application;
- enregistrée dans la liste des pièces;
- réutilisable hors ligne;
- affichée en lecture seule.

### 8.2 Scanner un code QR

Fonctions du scanner :

- caméra arrière;
- détection automatique;
- lampe torche;
- annulation.

Trois cas sont possibles :

1. le code appartient déjà à une pièce : la pièce s'ouvre;
2. le code contient une URL : l'application propose le téléchargement;
3. le code est nouveau : l'application propose de choisir un fichier 3D à associer.

### 8.3 Lecteur 3D

Dans la visualisation 3D :

- touchez et glissez pour tourner;
- pincez pour zoomer;
- glissez avec deux doigts pour déplacer selon les commandes de la vue;
- affichez ou masquez les arêtes;
- affichez les dimensions d'encombrement.

La vue est uniquement informative. Elle ne remplace pas une inspection du modèle CAO complet ni un contrôle géométrique.

---

## 9. Carnet de soudure

L'onglet inférieur **Carnet** ou la page **Mon Carnet** centralise les données personnelles enregistrées sur l'appareil.

### 9.1 Mes machines

Créez une machine avec :

- nom;
- marque;
- modèle;
- type de poste;
- tension;
- ampérage minimum;
- ampérage maximum;
- numéro de série;
- notes;
- photo.

Une machine peut avoir plusieurs setups. Supprimer une machine ne supprime pas ses setups : ils sont détachés de la machine.

### 9.2 Mes setups

Un setup permet d'enregistrer :

- titre;
- projet;
- machine liée;
- métal de base principal;
- métal de base secondaire;
- procédé;
- métal d'apport;
- diamètre;
- gaz;
- tension;
- ampérage;
- vitesse de fil;
- vitesse de déplacement;
- poussée de fil;
- épaisseur;
- position;
- type de joint;
- chanfrein;
- jeu à la racine;
- remarques;
- photos.

Fonctions de la liste :

- rechercher par titre ou projet;
- filtrer par machine;
- ouvrir un setup;
- modifier un setup;
- ajouter des photos;
- supprimer un setup.

### 9.3 Favoris

Les favoris sont des réglages rapides d'« Paramètres de soudage » enregistrés depuis la carte de résultat. Ils contiennent toutes les sélections techniques nécessaires pour rouvrir le réglage.

### 9.4 Certifications

Deux familles sont disponibles :

- qualification de soudage;
- carte ou attestation de sécurité.

Pour une qualification, saisissez notamment :

- nom ou certification;
- émetteur;
- numéro;
- date de début;
- date d'expiration;
- portée;
- normes ou procédé;
- photo;
- rappels activés ou désactivés.

L'application affiche :

- valide;
- expire bientôt;
- expire aujourd'hui;
- expirée depuis X jours;
- sans date d'expiration.

Elle signale les qualifications arrivant dans les 90 jours. Le bouton **Tester les rappels** vérifie les permissions Android et envoie une notification d'essai.

### 9.5 Traçabilité des soudures

Créez d'abord un projet, puis ajoutez les soudures une par une.

Informations possibles :

- projet ou chantier;
- client;
- référence de plan;
- DMOS/WPS;
- soudeur;
- numéro de soudeur;
- procédé;
- joint;
- position;
- matériau;
- épaisseur;
- métal d'apport;
- coulée ou lot;
- date;
- contrôle visuel;
- CND : VT, PT, MT, UT, RT, selon les champs disponibles;
- notes;
- statut;
- photo.

Vous pouvez modifier, dupliquer ou supprimer les fiches selon les actions disponibles dans la page.

### 9.6 Fiche de travail

La fiche de travail rassemble pour une pièce :

- pièce ou projet;
- numéro de plan ou de job;
- nom du soudeur;
- date;
- épaisseur;
- setup du carnet;
- préchauffage;
- cale de bridage;
- remarques;
- lignes de signature.

Options :

- imprimer directement;
- partager le PDF;
- laisser les champs vierges pour impression manuscrite;
- ajouter ou retirer le préchauffage;
- ajouter ou retirer la cale.

### 9.7 Croquis

Permet de dessiner à main levée :

- pièce;
- rampe;
- joint;
- longueur;
- cote;
- repères.

Fonctions :

- nouveau croquis;
- dessin au doigt;
- nom du document;
- statut en cours ou terminé;
- impression ou partage;
- sauvegarde locale.

### 9.8 Sauvegarde spécifique du carnet

Dans Mon Carnet :

- **Sauvegarder le carnet** crée un fichier .zip;
- **Restaurer une sauvegarde** sélectionne un fichier créé par l'application.

Cette sauvegarde concerne les machines, setups, certifications, photos et traçabilité. Les éléments déjà présents ne sont pas écrasés à la restauration.

---

## 10. Réglages de l'application

Ouvrez l'engrenage ⚙ ou **Réglages de l'appli** dans le menu.

### 10.1 Accueil

Vous pouvez :

- masquer ou afficher chaque page;
- changer l'ordre des tuiles;
- rétablir la disposition par défaut.

### 10.2 Outils récents

Option :

- activer ou désactiver les raccourcis récents;
- choisir le nombre de récents affichés;
- vider la liste des récents.

Les raccourcis peuvent provenir des tuiles de l'accueil, des raccourcis de recherche ou des résultats de recherche.

### 10.3 Mode gants

Activez **Gros boutons** pour agrandir :

- boutons;
- champs;
- cases;
- tuiles;
- éléments tactiles des pages ouvertes ensuite.

Il est recommandé pour une utilisation sur chantier ou avec des gants épais.

### 10.4 Apparence

#### Thèmes disponibles

Selon la configuration, l'application peut proposer :

- automatique;
- clair;
- sombre;
- atelier;
- acier;
- contraste élevé.

En mode automatique, l'application suit le thème clair ou sombre du téléphone.

#### Couleur d'accent

Choisissez une couleur d'accent pour :

- les boutons principaux;
- les bordures actives;
- les badges;
- certains éléments sélectionnés.

Le thème et la couleur sont mémorisés sur l'appareil.

### 10.5 Mes données

Voir la section suivante pour les fonctionnalités **Exporter** et **Importer**.

### 10.6 Aide

- Revoir l'écran de bienvenue;
- vider la liste des récents.

---

## 11. Sauvegarde et restauration

### Sauvegarde complète

Depuis **Réglages de l'appli → Mes données**, utilisez **Exporter mes données**.

La sauvegarde peut contenir :

- carnet complet;
- machines;
- setups;
- certifications;
- photos;
- traçabilité;
- pièces 3D;
- favoris;
- thèmes;
- unités;
- accueil;
- cales mémorisées;
- outils récents;
- autres fichiers de données présents à la racine de l'application.

Le fichier est un .zip. Vous pouvez le conserver dans votre téléphone, votre ordinateur ou votre espace cloud.

### Importation complète

Depuis **Réglages de l'appli → Mes données**, touchez **Importer mes données** puis choisissez le .zip.

L'application vous demande si vous souhaitez aussi remplacer :

- le thème;
- les unités;
- l'accueil;
- les options mémorisées;
- les autres réglages.

Comportement normal :

- les données absentes sont ajoutées;
- les données déjà présentes ne sont pas remplacées;
- les réglages ne sont remplacés que si vous confirmez l'option.

Fermez puis rouvrez l'application si les réglages importés ne semblent pas appliqués immédiatement.

### Recommandations

- exportez avant une réinitialisation du téléphone;
- ne partagez pas une sauvegarde contenant des photos sans autorisation;
- vérifiez que le fichier est bien un .zip généré par WildArc;
- conservez une copie hors de l'appareil;
- testez une restauration sur une sauvegarde récente avant une migration importante.

---

## 12. Sécurité et limites

### 12.1 Réglages de soudage

Les valeurs ne remplacent pas :

- la DMOS/WPDS;
- la PQR;
- la fiche technique du consommable;
- la fiche du poste;
- la procédure du fabricant;
- les normes CSA/CWB en vigueur;
- la décision d'un surveillant qualifié.

### 12.2 Électrodes et étuve

L'exposition maximale dépend du fabricant, du revêtement et du lot. La page fournit des familles générales. Consultez toujours la fiche du fournisseur avant d'utiliser ou reconditionner une électrode.

### 12.3 Préchauffage

La température cible doit être validée selon le procédé, l'épaisseur, l'énergie apportée, la fissurabilité du matériau et la procédure approuvée.

### 12.4 Patrons et impression

Avant une découpe :

1. vérifiez toutes les dimensions;
2. imprimez une page test;
3. mesurez un segment connu avec une règle;
4. confirmez l'échelle à 100 %;
5. désactivez toute option « ajuster à la page »;
6. vérifiez les marges de l'imprimante;
7. assemblez les pages avant le marquage final;
8. prévoyez les tolérances de pliage ou de découpe.

### 12.5 Niveau numérique

Ne posez pas le niveau sur une pièce instable. Évitez un étui épais ou une bosse d'appareil sous le téléphone. La mesure doit être vérifiée avec un niveau étalonné pour un travail exigeant.

### 12.6 Pièces 3D

Les fichiers STEP lourds peuvent prendre du temps à importer. La vue 3D peut simplifier ou interpoler certaines géométries. Ne prenez aucune décision dimensionnelle directement sur une conversion non vérifiée.

### 12.7 Confidentialité

L'application indique ne demander aucun compte ni publicité. Les données créées restent sur l'appareil. La sauvegarde locale, les photos et les pièces peuvent contenir des informations de chantier : protégez-les comme un document professionnel.

---

## 13. Dépannage

### La caméra ne s'ouvre pas

- vérifiez la permission caméra dans les réglages Android;
- redémarrez l'application;
- nettoyez l'objectif;
- utilisez une lumière suffisante;
- assurez-vous que le code QR n'est pas plié ou fortement déformé.

### Un fichier 3D ne s'ouvre pas

- vérifiez le format pris en charge;
- exportez le fichier natif CAD en STEP;
- vérifiez que le fichier n'est pas protégé;
- essayez un fichier plus léger;
- vérifiez la taille disponible sur le téléphone.

### Une valeur ou une liste manque

- changez d'abord le procédé;
- vérifiez les options disponibles pour le métal;
- certains gaz ou diamètres disparaissent selon le métal d'apport;
- si le métal d'apport est autoprotégé ou SMAW, aucun gaz n'est attendu;
- utilisez la recherche globale pour retrouver l'outil.

### Les notifications de certification ne se montrent pas

- vérifiez les notifications Android;
- vérifiez la permission de l'application;
- utilisez **Tester les rappels**;
- vérifiez que les rappels sont activés pour la qualification concernée.

### Une sauvegarde ne s'importe pas

- confirmez que le fichier se termine par `.zip`;
- choisissez un fichier créé par la fonction Exporter ou Sauvegarder;
- vérifiez que le fichier n'est pas corrompu;
- sauvegardez à nouveau une copie saine.

### Les réglages importés ne s'appliquent pas

- fermez entièrement l'application;
- rouvrez-la;
- vérifiez que l'option de remplacement des réglages avait été choisie;
- les données existantes ne sont pas écrasées automatiquement.

### La liste ou l'accueil semble vide

- ouvrez les réglages de l'accueil;
- vérifiez que les tuiles ne sont pas toutes masquées;
- utilisez **Rétablir l'accueil par défaut**;
- vérifiez que le mode édition n'est pas resté actif.

---

## Raccourcis utiles

| Besoin | Chemin rapide |
|---|---|
| Trouver rapidement un outil | Icône 🔍 |
| Modifier les tuiles | Appui long sur une tuile |
| Ajuster les boutons | Réglages de l'appli → Mode gants |
| Modifier le thème | Réglages de l'appli → Apparence |
| Changer les unités | Paramètres de soudage → UNITÉS |
| Sauvegarder le téléphone | Réglages de l'appli → Mes données → Exporter |
| Ouvrir une pièce 3D | Bouton rouge SCANNER PLAN |
| Enregistrer un réglage | Carte de résultat → ☆ Ajouter aux favoris |
| Voir les certifications | Barre du bas → Certifications |
| Voir les machines et setups | Carnet → Mes machines / Mes setups |
| Dessiner ou annoter | Carnet → Croquis |
| Créer une fiche chantier | Carnet → Traçabilité des soudures |
