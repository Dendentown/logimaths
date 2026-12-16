# Logimaths

Jeu de logique : l'élève construit une **machine de vérification** sous forme de logigramme, puis la teste avec des nombres.


## Deux versions du jeu
- **Version normale** (https://dendentown.github.io/logimaths/) : seulement les 4 exercices de l'expérimentation, une seule version par exercice (pas de bouton ⭐).
  - Test initial – Exercice 1 : « Triangle constructible : somme des angles ».
  - Test initial – Exercice 2 : « Triangle isocèle : calculer un angle », version 4.
  - Expérience – Exercice 1 : « Pythagore : calculer une longueur », version 2 (on calcule l'hypoténuse BC).
  - Expérience – Exercice 2 : « Pythagore : calculer une longueur », version 3 (on calcule le petit côté AB).
- **Version dev** (https://dendentown.github.io/logimaths/?dev) : toutes les activités et toutes leurs versions, comme avant. Elle n'apparaît pas dans le menu, comme pour Opdivers : « DEV » s'affiche à côté du titre, et elle s'installe comme une appli à part (« Logimaths DEV »).
## Arithmétique

### Multiple de 10
- Entrée : `n = [   ]`
- Condition : « Le chiffre des unités de n est 0 »
- Sorties : « n est un multiple de 10 », « n n'est pas un multiple de 10 »

### Multiple de 5
- Entrée : `n = [   ]` (case où l'on glisse un nombre)
- Conditions : « Le chiffre des unités de n est 0 », « Le chiffre des unités de n est 5 »
- Sorties : « n est un multiple de 5 », « n n'est pas un multiple de 5 »

On glisse un nombre dans la case vide de `n = [   ]`, puis on clique sur **Lancer la vérification** : les blocs traversés s'allument en **blanc**, et la sortie atteinte s'affiche en **vert** (bonne réponse) ou en **rouge** (mauvaise réponse).

### Multiple de 3 (⭐ version simplifiée)
- Sans boucle. Entrée : `n = [   ]`
- Action : « On calcule la somme des chiffres de n » : la somme se construit chiffre par chiffre dans la bulle (somme = 2 + 0 + 2 + 4, puis = 8) ; chaque chiffre ajouté clignote en doré dans la bulle et dans le Début
- Condition : « Est-ce que la somme des chiffres de n est un multiple de 3 ? » : la bulle affiche « 12 = 3 × 4 » puis « 12 est un multiple de 3 », ou « 13 n'est pas un multiple de 3 » ; la somme clignote aussi dans la bulle du calcul
- Fin : « n est un multiple de 3 », « n n'est pas un multiple de 3 »

### Multiple de 3
- Avec une boucle et une seule variable k. Entrée : `n = [   ]` (n ne change jamais), avec k affiché à côté, et l'historique de ses valeurs (k = 4539 → 21 → 3)
- Actions : « k prend la valeur n », « k prend la valeur de la somme des chiffres de k » (la somme se construit chiffre par chiffre ; les chiffres de k clignotent dans la bulle et dans le Début)
- Conditions : « Est-ce que k = 3, k = 6 ou k = 9 ? » (bulle : « 21 ≠ 3, 21 ≠ 6 et 21 ≠ 9 » ou « 3 = 3 / k = 3 »), « Est-ce que k < 10 ? »
- Fin : « n est un multiple de 3 », « n n'est pas un multiple de 3 »
- Idée : à chaque tour, k est remplacé par la somme de ses chiffres (4539 → 21 → 3) ; on s'arrête dès que k vaut 3, 6 ou 9 (multiple), ou dès que k < 10 sans être 3, 6 ou 9 (pas multiple).

### Multiple de 7
- Entrée : `n = [   ]` (n ne change jamais)
- Actions (nouveaux blocs) : « r prend la valeur n », « r prend la valeur r − 7 » — permettent de faire une **boucle**
- Conditions : « r ≥ 7 », « r = 0 »
- Fin : « n est un multiple de 7 », « n n'est pas un multiple de 7 »
- Pendant la vérification, la valeur de r s'affiche à côté de n ; à la fin, le jeu affiche la division euclidienne (ex. 30 = 7 × 4 + 2).

## Algèbre

### Solution d'une équation
- Équation : 3x − 5 = 2x + 1. Entrée : `x = [   ]` (nombres négatifs et décimaux possibles)
- Actions : « On calcule 3x − 5 », « On calcule 2x + 1 » — le calcul s'affiche à côté du bloc, ligne par ligne
- Condition : « 3x − 5 = 2x + 1 » (les deux blocs de calcul clignotent quand on la teste)
- Fin : « x est solution de l'équation », « x n'est pas solution de l'équation »
- Bonne fin sans avoir calculé les deux membres avant la comparaison : il manque une étape (orange).

## Géométrie

### Théorème de Pythagore 1 (cachée : plus proposée dans le menu)
- On connaît les angles du triangle ABC. Entrée : `Â ; B̂ ; Ĉ = [   ]`
- Conditions : « Le triangle ABC est rectangle en A », « Le triangle ABC est rectangle en B », « Le triangle ABC est rectangle en C »
- Fin : « BC² = AB² + AC² », « AC² = AB² + BC² », « AB² = AC² + BC² », « On ne peut pas conclure avec le théorème de Pythagore »

### Pythagore : calculer une longueur (⭐ version 1, ⭐⭐ version 2, ⭐⭐⭐ version 3)
- Activité à part (dans le menu après « Théorème de Pythagore ») ; le bouton ⭐ passe de la version 1 à la version 2, puis à la version 3, et revient.
- Version 1 : triangle ABC, rectangle en A ou pas rectangle ; on cherche AB (hypoténuse [BC]). « Est-ce que le triangle ABC est rectangle en A ? », « AB² + AC² = BC² », puis un seul bloc « AB² + AC² − AC² = BC² − AC² / AB² = BC² − AC² » (plus haut que les autres) : à la vérification, « + 6² » et « − 6² » sont barrés en même temps, chacun par son trait en diagonale, la 2e ligne apparaît, puis une 3e ligne avec le calcul (« AB² = 64 ») ; Fin « AB = √(BC² − AC²) », qui devient « AB = √64 », puis « AB = 8 ». AB en bleu.
- Version 2 : on cherche l'hypoténuse BC. « Est-ce que le triangle ABC est rectangle en A ? », « AB² + AC² = BC² » (bloc plus haut : à la vérification, « 3² + 4² = BC² » puis « BC² = 25 »), Fin « BC = √(AB² + AC²) », qui devient « BC = √25 », puis « BC = 5 ». BC en bleu.
- Version 3 : comme la version 1 (on cherche AB), mais la simplification a son propre bloc : « AB² + AC² − AC² = BC² − AC² » (une seule ligne : « + 6² » et « − 6² » barrés), puis un bloc « AB² = BC² − AC² » (« AB² = 10² − 6² » clignote en entier, puis « AB² = 64 »), puis la Fin « AB = √64 », « AB = 8 ». Orange s'il manque un bloc.
- « Donc » seulement devant l'égalité de Pythagore (ni sur la ligne des valeurs, ni dans les autres blocs, ni dans la Fin).
- Pas de bulles à côté des blocs : les valeurs sont écrites dans les blocs. L'égalité de Pythagore garde sa ligne en lettres, et une deuxième ligne apparaît avec les longueurs connues (« AB² + 6² = 10² ») ; les blocs suivants et la Fin s'écrivent directement avec les valeurs (« AB² + 6² − 6² = 10² − 6² », « AB = √(10² − 6²) », puis « AB = √64 », « AB = 8 »). Chaque longueur connue clignote avec son côté sur la figure (les « − 6² » clignotent ensemble, sans rien sur la figure).

### Théorème de Pythagore (⭐⭐ et ⭐⭐⭐, comme avant)
- Les deux versions d'avant la nouvelle activité restent dans « Théorème de Pythagore » (normale → ⭐ → ⭐⭐ → ⭐⭐⭐ → normale), avec les bulles à côté des blocs : ⭐⭐ on cherche AB (hypoténuse [BC], trois blocs action : égalité de Pythagore, on enlève AC², AB² = BC² − AC²), ⭐⭐⭐ on cherche l'hypoténuse BC. Mêmes figures et même corrigé que « Pythagore : calculer une longueur », mais sauvegardées à part.

### Théorème de Pythagore 2 (cachée : c'est la ⭐ version simplifiée de Théorème de Pythagore)
- Les côtés sont notés a, b, c ; on connaît b et c, a = ? (en bleu sur la figure). Entrée : `Le triangle : [   ]`
- Conditions : « Le triangle est rectangle », « a est l'hypoténuse », « c est l'hypoténuse », « b est l'hypoténuse »
- Si une égalité est oubliée (Pythagore ou a² = …), la réponse n'est pas fausse : il manque une étape dans le raisonnement, la figure et la Fin passent en orange.
- Actions : « c² + b² = a² », « a² + b² = c² », « a² = c² − b² », « a² + c² = b² », « a² = b² − c² »
- Fin : « a = √c² − b² », « a = √b² − c² », « a = √c² + b² » (barre de la racine sur tout le calcul), « On ne peut pas utiliser le théorème de Pythagore », « C'est absurde »
- En arrivant sur une Fin de calcul, le bloc affiche l'égalité avec les valeurs, puis le terme sous la racine calculé, puis la valeur de a.

### Théorème de Pythagore
- Comme Théorème de Pythagore 2, mais avec les segments : on cherche AB (« ? » en bleu sur [AB]), on connaît AC et BC (seule la longueur est écrite sur la figure).
- Conditions : « Est-ce que le triangle ABC est rectangle en A ? », « … en B ? », « … en C ? » (pendant la vérification, seul l'angle au sommet clignote : l'angle droit s'il y est, sinon un arc de cercle tracé le temps du clignotement)
- Actions : « AC² + BC² = AB² », « AB² + AC² = BC² », « AB² = BC² − AC² », « AB² + BC² = AC² », « AB² = AC² − BC² »
- Fin : « AB = √AC² + BC² », « AB = √BC² − AC² », « AB = √AC² − BC² », « On ne peut pas utiliser le théorème de Pythagore »

### Angles complémentaires
- Entrée : deux angles adjacents de sommet O, définis par des points : on connaît toujours l'angle AOB (arc blanc avec sa mesure) et on cherche toujours l'angle BOC (arc bleu, sans nom : l'élève le retrouve grâce aux points). Angle droit codé au sommet → complémentaires ; sinon rien n'est codé.
- Condition : « Est-ce que AOB et BOC sont complémentaires ? » (angles avec chapeau ; les arcs et les côtés extérieurs clignotent)
- Fin : « BOC = 90° − AOB » (la Fin affiche ensuite le calcul et la valeur), « On ne peut pas calculer BOC »

### Angles supplémentaires
- Même principe : A, O et C alignés → supplémentaires ; l'angle plat est noté de l'autre côté de la droite (demi-cercle et « 180° »).
- Condition : « Est-ce que AOB et BOC sont supplémentaires ? »
- Fin : « BOC = 180° − AOB », « On ne peut pas calculer BOC »
- ⭐ Version simplifiée (pour les deux activités) : les anciennes figures avec les angles nommés x et y (« y = 35° » écrit, x en bleu) ; « Est-ce que x et y sont complémentaires / supplémentaires ? », « x = 90° − y » / « x = 180° − y », « On ne peut pas calculer x ».

### Angles complémentaires et supplémentaires (cachée : plus proposée dans le menu)

### Triangle isocèle : calculer un angle (⭐ version 1, ⭐⭐ version 2, ⭐⭐⭐ version 3, ⭐⭐⭐⭐ version 4)
- Triangle ABC à main levée, sommet A en haut ; l'angle en B est connu (arc blanc et sa mesure), l'angle au sommet A est cherché (arc bleu et « ? »). Le codage AB = AC (un petit trait sur [AB] et sur [AC]) est dessiné seulement quand le triangle est isocèle en A ; certains triangles en ont l'air sans codage.
- Version 1 : « Est-ce que le triangle ABC est isocèle en A ? » ([AB] et [AC] clignotent), Fin « BÂC = 180° − 2 × AB̂C » (puis « BÂC = 180° − 2 × 50° », « BÂC = 80° ») ; sinon « On ne peut pas calculer BÂC ».
- Version 2 : « Est-ce que le triangle ABC a deux côtés égaux ? » (« deux côtés égaux » clignote dans la question, et sur la figure les deux côtés codés et leur codage ; rien s'il n'y a pas de codage), bloc action « ABC est isocèle en A », puis la même Fin.
- Version 3 : « Est-ce que le triangle ABC est isocèle en A ? » (les deux côtés codés et leur codage clignotent ; rien s'il n'y a pas de codage), bloc action « BÂC + 2 × AB̂C = 180° » (« Donc », puis la ligne « BÂC + 2 × 50° = 180° » où 50° clignote avec l'angle en B sur la figure), puis une 3e ligne « BÂC + 100° = 180° » (2 × 50° calculé), puis la Fin, qui fait le calcul comme le 2e bloc de « Pythagore : calculer une longueur » : « BÂC + 100° − 100° = 180° − 100° » (les « − 100° » clignotent, puis « + 100° » et « − 100° » sont barrés), « BÂC = 180° − 100° », « BÂC = 80° » ; BÂC est en bleu. Orange s'il manque la condition ou le bloc action.
- Version 4 : comme la version 3, mais la soustraction est un bloc action « BÂC + 2 × AB̂C − 2 × AB̂C = 180° − 2 × AB̂C » (« BÂC + 100° − 100° = 180° − 100° », les « 100° » barrés), et la Fin est « BÂC = 180° − 2 × AB̂C » (« BÂC = 180° − 100° » clignote en entier, puis « BÂC = 80° »). Orange s'il manque la condition ou un bloc action.
- Orange si on conclut sans avoir fait toutes les étapes.

### Angles correspondants : calculer un angle
- Figures avec les droites (d) et (d') et une sécante ; x et y sont toujours en position d'angles correspondants (« (d) // (d') » écrit quand elles sont parallèles ; certaines paraissent parallèles sans l'être). Un seul chemin : « Est-ce que les droites (d) et (d') sont parallèles ? », « Est-ce que x et y sont correspondants ? », Fin « x = y » (puis « x = 65° ») ; sinon « On ne peut pas calculer x ». Orange si on conclut sans avoir vérifié les deux conditions.

### Angles et droites parallèles
- Entrée : deux droites (AB) et (CD) coupées par la sécante (EF) en X et Y (les intersections, sommets des angles). A, B, C, D, E et F ne sont jamais sur les intersections. On connaît toujours l'angle BXE (arc blanc avec sa mesure) et on cherche toujours l'angle DYF (arc bleu) ; les points sont placés pour que ces noms correspondent à la figure.
- Droites parallèles : « (AB) // (CD) » est écrit en bas à droite de la figure ; sinon rien n'est écrit (certaines figures ont des droites qui paraissent parallèles sans que ce soit dit : on ne peut pas calculer).
- Conditions : « Est-ce que les droites (AB) et (CD) sont parallèles ? » (les droites et « (AB) // (CD) » clignotent), « Est-ce que BXE et DYF sont correspondants ? », « … alternes-internes ? », « … alternes-externes ? » (les deux arcs clignotent)
- Fin : « DYF = BXE » (puis « DYF = 65° »), « On ne peut pas calculer DYF »
- Orange si on conclut sans avoir vérifié que les droites sont parallèles
- ⭐ Version simplifiée : l'ancienne figure avec les droites (d) et (d') et les angles x et y (« (d) // (d') » écrit si elles sont parallèles, rien sinon) ; « Est-ce que les droites (d) et (d') sont parallèles ? », « Est-ce que x et y sont correspondants ? »…, Fin « x = y », « On ne peut pas calculer x ».

### Supplémentaires ou non ? / Complémentaires ou non ?
- Entrée : deux angles adjacents AÔB et BÔC, les deux mesures écrites (arcs blancs). Figures à main levée : l'angle AÔC dessiné n'est pas la somme (certaines figures paraissent alignées ou droites sans l'être).
- Action : « On calcule AÔB + BÔC » (la ligne « AÔB + BÔC = 35° + 145° » apparaît, puis chaque angle clignote avec sa mesure, dans la bulle et sur la figure, puis « = 180° »).
- Condition : « Est-ce que AÔB + BÔC = 180° ? » (ou 90°) ; la bulle montre « 180° = 180° » ou « 170° ≠ 180° » (la somme calculée clignote dans la bulle du calcul), puis « AÔB + BÔC = 180° » / « ≠ ».
- Fin : « AÔB et BÔC sont supplémentaires » / « ne sont pas supplémentaires » (ou complémentaires). Orange si la question est posée sans avoir calculé la somme avant.

### Angles : supplémentaires ? complémentaires ? (⭐ version 1, ⭐⭐ version 2)
- Même logigramme que « Supplémentaires ou non ? » (version 1) et « Complémentaires ou non ? » (version 2), mais sans bulles à côté des blocs : le bloc « On calcule AÔB + BÔC » s'écrit avec le calcul (« AÔB + BÔC = 50° + 120° », puis « = 170° », chaque angle clignote avec sa mesure et son arc), et le losange affiche la comparaison sous la question (« 170° ≠ 180° »).

### Triangle : est-il constructible ?
- Version simplifiée ([AB] toujours le plus grand côté, un seul cas), sans bulles : « On calcule AC + BC » s'écrit « AC + BC = 4 + 4 », « = 8 » dans le bloc, et le losange « Est-ce que AC + BC ≥ AB ? » affiche « 8 < 9 » sous la question (vérification pas à pas comme avant).

### Triangle constructible : somme des angles
- Toujours le même triangle ABC (à main levée), avec la mesure de ses trois angles. Un seul chemin, sans bulles : « On calcule BÂC + AB̂C + AĈB » (dans le bloc : « … = 50° + 60° + 80° », chaque angle clignote avec sa mesure et son arc, puis « = 190° »), « Est-ce que BÂC + AB̂C + AĈB = 180° ? » (bulle à côté du losange : « 190° ≠ 180° » — le 190° clignote aussi dans le bloc du calcul — puis « BÂC + AB̂C + AĈB ≠ 180° »), Fin « Le triangle ABC est constructible » / « n'est pas constructible ». Orange si la question est posée sans avoir calculé la somme.

### Triangle constructible
- Entrée : un triangle ABC donné par ses trois longueurs ; la figure est **à main levée** (même allure pour tous, pas à l'échelle), pour ne pas donner la réponse
- Conditions : « Est-ce que [AB] / [AC] / [BC] est le plus grand côté ? » (le côté clignote), puis l'inégalité triangulaire **large** : « Est-ce que AC + BC ≥ AB ? », « Est-ce que AB + BC ≥ AC ? », « Est-ce que AB + AC ≥ BC ? » (bulle : d'abord « 9 < 10 » — « ≥ » si c'est vrai, « < » sinon —, puis le 9 clignote avec le résultat du calcul, puis le 10 clignote avec la longueur sur la figure, puis la conclusion « AC + BC < AB »)
- Actions : « On calcule AC + BC », « On calcule AB + BC », « On calcule AB + AC »
- Fin : « Le triangle ABC est constructible », « Le triangle ABC n'est pas constructible » (un triangle aplati, avec l'égalité, est constructible), et « C'est absurde » pour la branche où aucun côté ne serait le plus grand
- Orange si la bonne Fin est atteinte sans avoir testé l'inégalité du plus grand côté, ou sans avoir calculé la somme avant

- ⭐ Version simplifiée : [AB] est toujours le plus grand côté et tous les triangles ont le même dessin : un seul cas. « On calcule AC + BC », « Est-ce que AC + BC ≥ AB ? », Fin « Le triangle ABC est constructible » / « n'est pas constructible ».

### Réciproque de Pythagore (⭐⭐ encore plus simplifiée)
- Troisième appui sur ⭐ dans « Réciproque de Pythagore » (normale → ⭐ côtés a, b, c → ⭐⭐ → normale).
- Triangle ABC dont [BC] est toujours le plus grand côté : un seul cas. « On calcule BC² », « On calcule AB² + AC² », « Est-ce que BC² = AB² + AC² ? », Fin « ABC est rectangle en A » ou « ABC n'est pas rectangle ». Orange si l'égalité est testée sans les deux calculs avant.

### Réciproque et contraposée de Pythagore 1 (cachée : plus proposée dans le menu, gardée dans le fichier)
- On connaît les longueurs des côtés du triangle ABC (figures cotées).
- Conditions : « BC² = AB² + AC² », « AC² = AB² + BC² », « AB² = AC² + BC² »
- Fin : « ABC est rectangle en A / en B / en C », « ABC n'est pas rectangle »

### Réciproque de Pythagore
- Entrée : figure cotée du triangle ABC.
- Conditions : « [AB] / [AC] / [BC] est le plus grand côté », « BC² = AB² + AC² », « AC² = AB² + BC² », « AB² = AC² + BC² »
- Actions : « On calcule AB² », « On calcule AC² », « On calcule BC² », « On calcule AB² + AC² », « On calcule AB² + BC² », « On calcule AC² + BC² » — le détail du calcul s'affiche à côté du bloc, ligne par ligne en clignotant.
- Fin : « ABC est rectangle en A / en B / en C », « ABC n'est pas rectangle », « C'est absurde »
- Bonne fin mais égalité du plus grand côté non testée, ou calculs non faits avant ce test : la réponse n'est pas fausse, il manque une étape dans le raisonnement (orange).
- ⭐ Version simplifiée : le même logigramme avec les côtés nommés a, b et c (pas de noms de sommets ; « a=5 » écrit sur la figure). Conditions « Est-ce que le côté a est le plus grand côté ? »…, « Est-ce que a² = b² + c² ? »… ; actions « On calcule a² », « On calcule b² + c² »… ; Fin « Le triangle est rectangle », « Le triangle n'est pas rectangle », « C'est absurde ».

Sur les figures d'angles, les points sont marqués par une petite croix, avec leur nom juste à côté ; les sommets (O, X, Y) ne sont pas marqués.

## « Donc » et « D'après »
- Une action sans calcul (une proposition comme « AB² + AC² = BC² » ou « AB² = BC² − AC² ») : quand la machine passe dessus, « Donc » apparaît doucement (même couleur que le texte), puis la proposition apparaît en clignotant doucement ; « Donc » y reste jusqu'à la fin de la vérification. Pas de « Donc » pour « On calcule… » ni pour « k prend la valeur… ».
- Une Fin : si la réponse est juste (ou juste mais incomplète), « Donc » apparaît d'abord, puis la conclusion apparaît en clignotant (« Donc le triangle ABC est constructible »), puis les calculs de la Fin, puis la couleur.
- Une égalité déduite (« AB² + AC² = BC² », « AB² = BC² − AC² », « a² + b² = c² »…) : une bulle à gauche du bloc reprend l'égalité avec les longueurs connues du triangle à la place de leur nom (« Donc 3² + 4² = BC² ») ; il ne reste que la longueur cherchée. La ligne apparaît, puis chaque longueur connue clignote avec son côté sur la figure (10 avec [BC], puis 6 avec [AC]) ; dans le bloc « AB² + AC² − AC² = BC² − AC² », ce sont les deux « − 6² » qui clignotent ensemble (rien ne clignote sur la figure). « Donc » n'y est que si les connecteurs logiques sont affichés.
- Les égalités de Pythagore (même quand les connecteurs sont cachés) : avant que le bloc s'allume, une bulle apparaît sur la flèche qui y mène : « D'après » apparaît doucement (même couleur que le texte), puis « le théorème de Pythagore » apparaît en fondu et clignote doucement.

## Conditions avec les valeurs
Toutes les conditions sont des questions : « Est-ce que le triangle est rectangle ? », « Est-ce que BC² = AB² + AC² ? » (l'égalité est écrite sur une seule ligne, sous « Est-ce que »).
Quand la machine arrive sur une condition : 1) le losange s'allume en blanc ; 2) la vérification se fait (ce qui est vérifié clignote en doré, la bulle apparaît) ; 3) la sortie « Oui » ou « Non » s'allume.
Pour chaque condition qui est une égalité ou une inégalité, une petite bulle noire apparaît à gauche du losange :
1. les nombres comparés, avec le bon symbole : « 25 = 25 », « 60,84 ≠ 61 », « 4 < 10 » ;
2. puis la relation en lettres avec le symbole obtenu : « BC² ≠ AB² + AC² », pour montrer qu'on a vérifié.
Les valeurs calculées plus tôt sur le chemin (bulles des blocs « On calcule », variable k ou r) qui apparaissent dans la bulle clignotent en même temps.
Les bulles de calcul des actions sont aussi à gauche du bloc (elles passent à droite s'il n'y a pas la place).

## Résolution
Quand une condition parle d'un segment ou d'un côté (« [AB] est le plus grand côté », « le côté a est l'hypoténuse »), ce segment clignote en même temps dans la question et sur la figure.
Le bouton **💡 Résolution** (en bas à gauche de la zone de dessin, à droite de « Tout effacer ») affiche le logigramme corrigé de l'activité, cadré sur l'écran. Si un logigramme est déjà construit, il faut cliquer une deuxième fois pour confirmer (il sera remplacé).
Dans les corrigés, les conditions qui se ressemblent sont alignées sur une même ligne, dans l'ordre de vérification. Les colonnes sont resserrées et les lignes espacées : le corrigé tient en largeur, on défile seulement de haut en bas. Le Début est placé juste au-dessus du premier bloc.
Les flèches « Non » montent (ou descendent) d'abord, puis entrent dans le bloc suivant par le haut, avec des angles arrondis : elles ne passent plus sous les bulles. Les flèches sont plus épaisses quand on dézoome.

## Séance en classe (professeur / élèves)
- Bouton **👥 Classe** en haut. **Professeur** : mot de passe, puis « Lancer une séance ». **Élèves** : « Je suis élève », le code et leur prénom (ou scanner le QR code).
- **Écran du professeur** : la présentation habituelle du jeu, avec à côté de chaque élément le bouton qui le montre ou l'autorise aux élèves (**vert** = les élèves l'ont, **gris** = fermé) :
  - sous chaque cas : **👁** (les élèves voient le cas) et **▶** (ils peuvent le vérifier) ; un cas visible mais pas encore vérifiable porte un 🔒 chez l'élève ;
  - à côté de « Tout tester » : **👥 Élèves : oui / non** ;
  - sous « Résolution » : **💡 Donner le bouton aux élèves** et **📺 Montrer la résolution à tous** (le corrigé s'affiche chez eux sans effacer leur travail).
- **Panneau de droite** : code de la séance (et QR code), raccourcis « Tous les cas », « Toutes les vérifs », « Tout refermer », puis la **liste des élèves** : connecté ou non, avancement (blocs, flèches, cas testés en vert / orange / rouge), droits pour cet élève seulement (▶ ⏩ 💡 📺) et **👁 Voir** son logigramme sur l'écran du professeur (« ↩ Revenir » pour retrouver le sien). Le bouton « 👥 Séance … » du haut affiche ou cache ce panneau.
- Les élèves n'ont que l'activité choisie par le professeur ; quand il change d'activité, tout le monde suit et tous les droits sont refermés.
- Relais : Firebase (même base que Rob et La Ruée vers l'Or), dans `games/<CODE>` ; une séance est effacée au bout de 24 h. Bibliothèques dans `lib/`. Mot de passe du professeur : empreinte `EMPREINTE` dans le module `Classe`.

- 🔗 Connecteurs logiques : oui / non (panneau du professeur ; hors séance, bouton « 🔗 Connecteurs » avec une case à cocher, à côté de « Pas à pas », mémorisé dans le navigateur) : affiche ou cache « Donc » et « D'après » pendant les vérifications, pour toute la séance (élèves et professeur). Le choix est gardé quand on change d'activité ou qu'on referme tout.

## Comment jouer
- **🗑 Tout effacer** (en bas à gauche de la zone de dessin) : efface tout son logigramme de l'activité ; il faut cliquer deux fois pour confirmer.
- Bouton **👣 Pas à pas** (pour le professeur) : pendant une vérification, chaque étape (bloc qui s'allume, ligne de calcul, clignotement, bulle, Oui/Non) attend un appui pour avancer : **barre Espace**, **flèche →** ou le bouton **▶** ; on peut **reculer** d'une étape avec la **flèche ←** ou le bouton **◀**. Les deux boutons ronds, semi-transparents, sont en bas à gauche et à droite de la zone de dessin (faciles à toucher avec les doigts sur téléphone) et n'apparaissent qu'en mode pas à pas. Les clignotements continuent tant qu'on n'a pas avancé. « Tout tester » n'est jamais pas à pas.
- Dans les calculs avec des longueurs (« AC + BC = 4 + 5 », « AB² = 5² »), chaque côté clignote avec son nombre et le segment sur la figure, l'un après l'autre.
- Pendant la vérification, les valeurs comparées, les calculs, l'angle droit, le chiffre des unités et les côtés clignotent en **doré** (trois éclats). Les blocs « On calcule » ne changent pas de couleur pendant la vérification d'une condition : seules les valeurs de leurs bulles clignotent (le rappel).
- Le bouton **🐢 ×1** après « Tout tester » change la vitesse : 🐢 ×1 (lent), 🐇 ×2, 🚀 ×4. Le choix est gardé dans le navigateur.
- Le message en bas dit simplement « ✔ Réponse juste », « ✘ Réponse fausse » ou « ⚠ Réponse juste mais incomplète » (et, avec « Tout tester », pour combien de valeurs).
- Le bouton en haut (avec le titre de l'activité) ouvre le menu des activités, rangées par thèmes. L'activité en cours est en blanc.
- Glisser un bloc de la palette dans la zone (ou le toucher).
- Toucher un point jaune ● (sortie d'un bloc, « Oui » / « Non »), puis toucher le bloc d'arrivée pour tracer une flèche.
- Toucher une flèche pour l'effacer, × pour supprimer un bloc.
- Glisser un nombre dans la case `n = [   ]` (ou le toucher), puis cliquer sur « Lancer la vérification ».
- « Tester tous les nombres » : la machine est validée si elle répond juste pour tous.

## Créer un modèle
Le bouton **＋ Créer un modèle** (à côté de « Tout tester ») ouvre une fenêtre pour fabriquer sa propre valeur de test :
- activités avec un nombre : on choisit n ;
- Théorème de Pythagore 2 et 3 : les deux longueurs connues et l'hypoténuse ;
- Théorème de Pythagore 1 : les trois angles, et les mesures à écrire sur la figure ;
- Réciproque et contraposée de Pythagore 1 et 2 : les longueurs AB, AC et BC.
La figure se dessine en direct, les valeurs impossibles sont refusées (somme des angles ≠ 180°, triangle qui n'existe pas…).
Les modèles s'ajoutent aux valeurs de test (bordure en pointillés), sont gardés dans le navigateur et se suppriment avec la croix.

## Ajouter une activité
Dans `index.html`, copier un objet du tableau `ACTIVITES` (en haut du script), choisir son thème (`theme` : « Arithmétique », « Algèbre » ou « Géométrie » ; un nouveau thème s'ajoute dans la liste des thèmes, juste avant la construction du menu) et changer les conditions, les sorties, la fonction `attendu` et la liste `nombres`.
