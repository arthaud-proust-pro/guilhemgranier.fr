---
isPage: true
draft: false
title: "Construire un test de profilage charge-vitesse sur la base de la
  traction : deux ans de tâtonnements"
description: "Cet article raconte deux années passées à essayer de construire un
  test que je pensais simple : établir le profil charge-vitesse d’un grimpeur
  sur la traction. Ce travail est devenu mon mémoire de Master 2 EOPS."
image:
  src: /images/uploads/traction-couverture.jpg
hero:
  cta:
    blank: false
  cta_second:
    blank: false
  align: end
  image:
    darken: true
    background_image: true
    src: /images/uploads/climber-recording-video-by-nathan-c.jpg
  text: Génèse d'un test
blocks:
  - type: figure
    figure:
      linear: false
      screenshot: false
      src: /images/uploads/capture-d-e-cran-2026-12-21-a-17.40.27.png
    grid: small
    offset: center
    background: false
  - notes:
      - text: Voir mon article « Mon approche de l’entraînement » sur ce site.
      - text: "Velocity Based Training : l’entraînement piloté par la vitesse
          d’exécution, mesurée répétition après répétition."
      - text: On mesure la vitesse de la traction à plusieurs charges. Les points
          s’alignent sur une droite, dont on tire F₀ (la force théorique
          maximale, à vitesse nulle), V₀ (la vitesse théorique maximale, sans
          charge) et Pmax (la puissance maximale).
    align: left
    grid: small
    text: >-
      Depuis 2022, j’interviens comme préparateur physique auprès de la
      sélection du Comité territorial Gironde de la FFME (la Team 33, des U15
      aux seniors) et lors des stages de l’équipe régionale Jeunes de
      Nouvelle-Aquitaine. Avec ces groupes, je fais passer une batterie de tests
      de ratios de force\[*] pour repérer le maillon faible de chacun et
      individualiser la préparation.


      Dans cette logique de « profilage » de l’athlète, un nouveau besoin est apparu : mes tests ne disaient rien de la capacité d’un grimpeur à produire de la force vite (puissance). D’où l’idée de m’inspirer du VBT\[\*] et de construire un profil charge-vitesse\[\*] sur le geste roi du grimpeur : la traction.
    background: false
    cta:
      blank: false
    offset: center
    title: Préambule
    type: paragraph
  - notes:
      - text: Un capteur à fil qui mesure le déplacement et la vitesse de ce à quoi il
          est accroché, ici le baudrier du grimpeur.
    align: left
    grid: small
    text: >-
      J’ai commencé de la façon la plus logique qui soit : en achetant un
      capteur. Le Vitruve, un transducteur linéaire\[*] relié au grimpeur par un
      câble, avait bonne réputation dans les publications scientifiques, comme
      dans les salles de musculation. Quatre charges, une traction à vitesse
      maximale sur chacune, et la droite devait apparaître d’elle-même.


      Elle n’est jamais apparue. Essai après essai, une valeur venait systématiquement casser l’alignement des points. Le geste « juste » de la traction était impossible à reproduire d’une fois sur l’autre, et les vitesses mesurées ne se dispersaient pas assez pour dessiner un profil.


      Je me suis donc tourné vers ce que j’aurais peut-être dû lire en premier : la littérature.
    background: false
    cta:
      blank: false
    offset: center
    title: Premiers essais, premières déconvenues
    type: paragraph
  - type: figure
    figure:
      linear: false
      screenshot: false
      src: /images/uploads/img_0415.jpeg
      legend: Morin et Samozino (revue RS France Sport, décembre 2021)
    grid: small
    offset: center
    background: false
  - notes:
      - text: Le coefficient de détermination indique à quel point les points mesurés
          s’alignent sur la droite. Plus il est proche de 1, plus le profil est
          fiable.
    align: left
    grid: small
    text: >-
      Le travail de référence est celui de Guillaume Levernier, Pierre Samozino
      et Guillaume Laffaye. Avec des grimpeurs du top international, ils ont
      montré que les spécialistes de bloc se distinguent par une V₀ (vitesse
      maximale théorique) nettement plus élevée, alors que la force maximale ne
      différencie pas les disciplines. Leurs profils atteignaient des R²\[*]
      entre 0,93 et 0,99. Au moment où mon propre protocole prenait l’eau, cette
      fiabilité m’a frappé. Leur recette : des consignes d’exécution très
      strictes, et des conditions identiques pour tous.


      Du côté du saut, Jean-Benoit Morin, Pierre Samozino et leurs collègues ont posé deux idées qui m’ont accompagné jusqu’au bout. D’abord, un profil n’est validé que si le R² atteint au moins 0,96. Ensuite, il existe pour chaque athlète un profil optimal, et l’écart à cet optimal dit s’il manque plutôt de force ou plutôt de vitesse. Leurs mesures se faisaient avec une simple application de smartphone filmant à 240 images par seconde : My Jump.


      Enfin, la revue de Stefan Langer et ses collègues confirme ce que je sentais sur le terrain. En escalade, les protocoles de test partent un peu dans tous les sens, et aucun n’est devenu une référence partagée, comme peut l’être un test de VMA en course à pied.
    background: false
    cta:
      blank: false
    offset: center
    title: Ce que les chercheurs avaient déjà compris
    type: paragraph
  - type: figure
    figure:
      linear: false
      screenshot: false
      src: /images/uploads/capture-d-e-cran-2026-12-21-a-17.42.30.png
    grid: small
    offset: center
    background: false
  - notes:
      - text: "Une répétition maximale : la charge totale la plus lourde avec laquelle
          le grimpeur peut réaliser une traction."
    align: left
    grid: small
    text: >-
      Fort de ces lectures, j’ai monté un premier vrai protocole avec cinq
      grimpeurs de bloc de niveau national, deux femmes et trois hommes. L’idée
      était de croiser deux mesures : le Vitruve pour la vitesse, et un
      smartphone à 240 images par seconde pour repérer après coup les défauts
      d’exécution.


      Comme le bloc se joue sur les hautes vitesses, je voulais balayer un spectre très large : 40, 55, 70 et 85 % du 1RM\[*]. Mais ces grimpeurs tractent entre 1,44 et 1,94 fois leur poids de corps. Pour descendre à 40 %, il fallait donc les alléger, avec un contrepoids relié au baudrier par une poulie.


      C’est là que tout s’est compliqué. Placé devant le grimpeur, le contrepoids remontait le long de ses jambes à 1,5 m/s et partait dans tous les sens. Placé sur le côté, il tirait le bassin latéralement et cassait la trajectoire verticale. J’ai fini par accompagner la charge à la main, le plus légèrement possible, en sachant très bien que je faussais la mesure.


      Le verdict est tombé : trois profils sur cinq sous le seuil de 0,96. Chez un grimpeur, le R² plafonnait à 0,56. La vidéo a montré qu’au premier essai, allégé de 30 kg, il était tiré vers la gauche et compensait avec l’épaule et les jambes. L’essai aurait dû être refait. Dans le rush de l’expérimentation, mon manque d’expérience a fait défaut.


      J’en ai tiré plusieurs leçons. Le délestage pose trop de problèmes pour ce qu’il apporte, et je l’ai abandonné : la première charge serait désormais le poids de corps. Le câble du capteur gênait parfois les grimpeurs, et sa fréquence de 100 Hz (acquisition de 100 valeurs par seconde) semblait un peu juste pour des tractions aussi rapides. Les deux essais par charge et les trois minutes de repos rallongeaient beaucoup le test pour des résultats presque identiques d’un essai à l’autre.
    background: false
    cta:
      blank: false
    offset: center
    title: "Premier protocole : quand le contrepoids s’envole"
    type: paragraph
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: "Une idée un peu farfelue : suivre les têtes"
    text: >-
      La vidéo, prévue au départ comme simple témoin, a fini par ouvrir une
      autre porte. À la même époque, l’application My Jump Lab ajoutait une
      fonction de VBT : elle reconnaît de profil un disque de musculation sur
      une barre et en suit la vitesse, répétition après répétition.


      Sur mes tractions, il n’y avait pas de disque à suivre. J’ai donc tenté quelque chose d’assez farfelu : faire suivre à l’application la tête des grimpeurs, cette zone à peu près ronde que dessinent des cheveux foncés sur une nuque claire.


      Le résultat était prévisible. Pour quatre grimpeurs sur cinq, l’application perdait la tête en route, ou donnait des valeurs incohérentes. Mais pour le cinquième, le profil était valide (R² de 0,975) et les vitesses quasi identiques à celles du Vitruve. Ce n’était presque rien, et pourtant c’était la première fois que la vidéo me donnait un signal encourageant.
  - type: figure
    figure:
      linear: false
      screenshot: false
      src: /images/uploads/capture-d-e-cran-2026-12-21-a-18.02.42.png
    grid: small
    offset: center
    background: false
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: "Deuxième piste : My Jump Lab, et un mail qui débloque tout"
    text: >-
      J’ai donc creusé du côté de l’application du Dr Carlos Balsalobre. J’ai
      d’abord voulu lui faire détecter les disques de lest accrochés au
      baudrier. Trop proches du corps, trop instables : ce qui marche au
      développé couché ou au squat ne marche pas sur une traction lestée.


      J’ai ensuite collé dans le dos d’un grimpeur un cercle de papier de couleur vive, de 30 cm de diamètre, en espérant que l’application le prenne pour un disque. Détection instable, idée abandonnée.


      En désespoir de cause, j’ai écrit au Dr Balsalobre. Il m’a orienté vers une méthode plus ancienne et plus simple : renseigner la distance de tirage et la charge, puis marquer à la main, sur la vidéo, le début et la fin de chaque traction. Les premiers essais ont été très positifs. Restait à régler la question qui me poursuivait depuis le début : quelles charges choisir ?
  - type: figure
    figure:
      linear: false
      screenshot: false
      src: /images/uploads/img_6123.jpeg
    grid: small
    offset: center
    background: false
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: "Repenser les charges : le « spectre de charge »"
    text: >-
      Pour trancher, je me suis repenché sur trois années de tests : 36
      grimpeurs dont je connaissais le maximum en traction, 13 filles et 23
      garçons, 17,8 ans en moyenne. En moyenne, ils tractent 1,57 fois leur
      poids de corps, de 1,19 pour le plus faible à 1,94 pour le plus fort. Deux
      tiers d’entre eux se situent entre 1,4 et 1,8. L’écart entre filles et
      garçons est d’ailleurs moins marqué que je ne l’imaginais.


      Un deuxième chiffre s’est révélé plus parlant : l’écart entre le poids du grimpeur et la charge maximale qu’il peut tracter. Je l’ai appelé le « spectre de charge ». Plus il est large, plus on peut explorer une large palette de qualités. Plus il est étroit, plus la mesure devient difficile.


      La règle est devenue très simple. On découpe ce spectre en quatre :


      Charge 1 : le poids de corps.


      Charge 2 : le poids de corps plus un quart du spectre.


      Charge 3 : le poids de corps plus la moitié du spectre.


      Charge 4 : le poids de corps plus les trois quarts du spectre.


      Prenons un exemple fictif : un grimpeur de 60 kg qui tracte 96 kg au total a un spectre de 36 kg. Il sera testé à 60, 69, 78 et 87 kg. Sur mon groupe de 36, ces charges tombent en moyenne à 65, 74, 82 et 91 % du maximum, bien au-dessus de mon premier protocole.


      C’est un pas de côté par rapport aux protocoles du saut vertical, où les charges sont les mêmes pour tout le monde. Ici, chaque grimpeur a ses propres charges, calculées en quelques secondes.
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: Enfin un test qui tient
    text: >-
      Le deuxième protocole a réuni dix grimpeurs de 15 à 21 ans, de niveau
      régional à national, une fille et neuf garçons. Une seule traction par
      charge, à vitesse maximale, départ bras tendus, menton au-dessus de la
      barre, sans aide des jambes ni du bassin. Je leur demandais aussi de tirer
      de façon symétrique, sans lancer le mouvement d’un bras, ce qui arrive
      souvent quand la charge monte.


      Cette fois, neuf profils sur dix ont été validés. Le seul échec concerne un grimpeur de 49 kg qui tracte 1,22 fois son poids. Son spectre de charge ne faisait que 11 kg, soit des paliers de 2,8 kg, bien trop proches pour distinguer quoi que ce soit. Après deux ans de tâtonnements, j’avais un test stable, simple à installer et rapide à faire passer.
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: Faire parler les données
    text: >-
      Un R² au-dessus de 0,96 dit que le test s’est bien passé. Il ne dit rien
      du grimpeur. J’ai donc récupéré les vitesses mesurées par l’application et
      recalculé moi-même F₀, V₀ et Pmax pour chacun.


      Le premier indicateur est la pente de la droite, le « slope ». Une pente forte traduit une tendance « force », une pente faible une tendance « vitesse ». Ce n’est pas un modèle, juste une orientation. Elle ne suit d’ailleurs pas la puissance : la Pmax la plus élevée du groupe a une pente plutôt faible, et la deuxième a la pente la plus forte.


      Le second indicateur est la Pmax rapportée au poids de corps. Dans une activité où l’on lutte contre la gravité, cela me paraît plus juste, à la manière des watts par kilo en cyclisme. Le classement du groupe change d’ailleurs complètement. Reste à savoir si un grimpeur de niveau national doit se situer entre 10 et 12 W/kg : c’est une référence qu’il faudra construire.


      J’ai aussi tenté un regroupement statistique, une analyse en composantes principales, que j’ai fait calculer par une IA faute de savoir le faire seul. Avec neuf grimpeurs, elle a surtout rangé ensemble des profils atypiques qui ne se ressemblaient pas du tout. J’ai préféré garder ma propre lecture, en trois groupes :


      Vitesse-puissance : deux grimpeurs très explosifs, avec une V₀ et une Pmax relative élevées.


      Intermédiaire : quatre grimpeurs dans le ventre mou du groupe, dont un qui manque nettement de vitesse.


      Atypique : trois grimpeurs aux profils déséquilibrés, l’un très fort mais lent, deux autres rapides mais peu puissants.


      C’est ce dernier groupe, avec le grimpeur intermédiaire en manque de vitesse, qui a le plus besoin d’une préparation individualisée. C’était précisément le but de toute cette démarche.
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: Ce qui reste à construire
    text: >-
      Le test tient, mais il a encore ses zones d’ombre. Je ne sais rien de sa
      reproductibilité d’un jour à l’autre. La prochaine étape sera de tester
      les mêmes grimpeurs trois fois, avec 24 heures de repos entre chaque
      séance, pour vérifier que leurs profils restent les mêmes.


      La distance de tirage reste aussi un point faible. Je la mesure au repos, bras tendus puis menton à hauteur de barre. Mais sur les charges légères, beaucoup de grimpeurs montent bien plus haut que le repère. J’ai préféré garder ce biais plutôt que de leur demander de freiner en fin de geste, ce qui fausserait la vitesse.


      Le test a enfin ses limites de public. Il ne fonctionne pas en dessous d’un ratio de 1,4 environ, ce qui exclut pour l’instant les U11 et U13. Avec eux, je privilégie de toute façon une approche éducative et préventive. Et mon échantillon reste petit et très masculin : à chaque séance de test, quelques filles manquaient à l’appel.
  - type: paragraph
    grid: small
    offset: center
    align: left
    cta:
      blank: false
    background: false
    title: Pour conclure
    text: >-
      Ce qui m’anime aujourd’hui, c’est de construire un profil charge-vitesse
      optimal pour la traction, comme Morin et Samozino l’ont fait pour le saut.
      Ce serait un outil formidable pour dire si un grimpeur est équilibré ou
      non, et surtout comment le faire progresser.


      En relisant ces deux années, je retiens surtout qu’aucune impasse n’a été inutile. Le contrepoids qui s’envole m’a appris l’importance des conditions d’exécution. La tête suivie à l’écran m’a mené vers la vidéo. Et un simple mail a parfois plus fait avancer le projet que des semaines d’essais.


      Un grand merci aux grimpeurs de la Team 33 et de l’équipe régionale, qui ont joué les cobayes pour des protocoles souvent infructueux, toujours chronophages et rarement amusants.
---
