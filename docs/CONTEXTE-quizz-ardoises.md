# Contexte projet : application de quizz « ardoises » pour soirées conviviales

> Document de contexte à fournir à l'agent lors de l'initialisation du projet (phase *new project* / *discuss*).
> Il décrit le besoin, les usages, les contraintes et le périmètre. Les choix techniques restent ouverts, sauf mention contraire.

---

## 1. Vision

Une application web **générique et réutilisable** pour animer un quizz en salle, façon jeu télé décalé. Les équipes répondent sur des **ardoises** (A, B, C ou D) et lèvent leur réponse toutes en même temps. Il n'y a **pas de buzzer et pas de prime à la rapidité**.

L'application remplace un diaporama : elle affiche les questions sur un vidéoprojecteur, gère le chrono et tient les scores. Les animateur·ices pilotent tout depuis un écran de régie.

Elle doit pouvoir servir à **n'importe quel quizz du même type** : soirée d'association, fête de quartier, anniversaire, séminaire. Il suffit de changer le fichier de contenu et quelques réglages (titre, couleurs, manches).

### Première utilisation (cas réel qui sert de référence)
- Soirée de Noël d'une association locale, **vendredi 18 décembre 2026**, dans une salle municipale.
- Environ 30 questions en 5 manches, plus 2 questions de départage (la 2ᵉ en réserve). Finale avec barème spécial : +2 / −1 / ardoise blanche 0. Durée d'environ 45 minutes.
- 6 à 10 équipes de 4 à 6 personnes, dont des enfants.
- Un duo d'animateur·ices, **sans arbitre** : la personne en régie, sur le portable, pilote le déroulé **et** compte les points.
- **Échéances** : décision go / no-go le **11/12/2026** (l'application est-elle utilisable ?) et répétition en conditions réelles le **16/12/2026**. Si l'application n'est pas prête, un PDF sert de solution de secours. L'application ne doit donc jamais être le seul moyen de faire le quizz.

---

## 2. Déroulé d'une question (la mécanique de jeu)

1. La régie affiche la **question** et ses **4 propositions A, B, C, D** sur l'écran projeté. Un·e animateur·ice la lit à voix haute.
2. La régie lance un **chrono de 30 s** (durée réglable). Il est bien visible à l'écran, avec un signal de fin visuel et sonore (son désactivable).
3. À la fin du chrono, les animateur·ices comptent « 1, 2, 3 ! » et **toutes les équipes lèvent leur ardoise**.
4. La régie **révèle la bonne réponse** à l'écran : la proposition correcte est mise en évidence et les autres sont estompées. L'**anecdote** associée s'affiche ensuite pour être racontée.
5. La régie indique pour chaque équipe si elle a **bon**, **faux** ou levé une **ardoise blanche** (pas de réponse). Les points sont calculés avec le **barème de la manche** : dans les manches normales, bonne réponse +1, mauvaise réponse 0, ardoise blanche 0 ; en finale, bonne réponse **+2**, mauvaise réponse **−1**, ardoise blanche **0**. Une équipe peut donc perdre des points, et un score peut devenir négatif.
6. Question suivante. À la fin de chaque manche, un **écran de scores** intermédiaire s'affiche.

Le jeu se termine par un **classement final** (podium), éventuellement précédé d'un **départage** en cas d'égalité.

### Départage (en cas d'égalité)
- Il ne concerne que les **équipes à égalité** pour la place qui compte (la 1ʳᵉ, par défaut ; éventuellement chaque marche du podium, à trancher).
- Chaque équipe concernée écrit un **nombre** sur son ardoise. Il n'y a pas de propositions A/B/C/D.
- L'équipe dont la réponse est **la plus proche** de la bonne réponse gagne, **qu'elle soit au-dessus ou en dessous** (écart absolu).
- **Plusieurs questions de départage**, posées dans l'ordre : on ne passe à la question suivante que s'il y a **encore égalité** (même écart). Le premier quizz en prévoit **deux** : la n° 1, puis la n° 2 en réserve.
- Le départage ne modifie pas les scores : il ne sert qu'à ordonner les équipes ex æquo.
- Régie : saisie du nombre de chaque équipe, puis calcul et affichage des écarts. Écran public : la bonne réponse, puis les réponses des équipes classées par écart.

---

## 3. Utilisateur·ices et écrans

| Rôle | Où | Besoins |
|---|---|---|
| **Public / équipes** | Écran projeté (vidéoprojecteur, souvent en 2ᵉ écran du portable) | Lisible de loin, gros caractères, fort contraste, rien d'autre que la question, le chrono, la réponse et les scores |
| **Régie** (animateur·ice) | Écran du portable | Piloter le déroulé, voir la question suivante et la bonne réponse **avant** de la révéler, lire les notes (anecdote, source), **saisir les résultats des équipes et corriger une erreur**. Il n'y a pas d'arbitre : la régie compte les points. |

**Deux écrans, un seul ordinateur** : un onglet (en pratique une fenêtre du navigateur, déplacée sur le vidéoprojecteur en plein écran) pour l'écran « Public », et un onglet sur l'écran du portable pour la « Régie ». La saisie des points doit donc être **très rapide** (quelques touches pour 6 à 10 équipes), car la même personne enchaîne aussi les questions.
| **Préparateur·ice** | Avant l'événement | Importer le contenu, configurer le quizz, tester |

### Écran « Public » (projeté)
- Écran d'accueil / d'attente : titre du quizz et visuel.
- Écran de titre de manche : nom, numéro, et barème s'il est spécial (par ex. « Bonne réponse +2, mauvaise réponse −1, ardoise blanche 0 »).
- Écran question : numéro, manche, énoncé, 4 propositions, chrono.
- Écran réponse : proposition correcte en évidence, puis anecdote.
- Écran scores : classement des équipes (barres ou liste), avec une animation légère quand les scores changent.
- Écran final : podium.
- **Jamais** d'information de régie visible par le public : ni la bonne réponse avant révélation, ni les notes.

### Écran « Régie »
- Vue de la question en cours **et** de la bonne réponse (en privé).
- Boutons : question précédente / suivante, lancer / pause / reset du chrono, révéler la réponse, afficher l'anecdote, afficher les scores, aller à une question précise.
- Saisie des résultats : pour chaque équipe, un choix rapide entre **bon / faux / ardoise blanche** (état par défaut à définir, par ex. « faux »), validation, **correction a posteriori** possible (± points, annuler). Les points sont calculés automatiquement selon le barème de la manche.
- Gestion des équipes : créer, renommer, supprimer, en début de partie. Les noms sont souvent rigolos et choisis sur place.
- Aperçu de ce qui est projeté.
- **Raccourcis clavier** pour les actions principales (suivant, chrono, révéler) **et pour la saisie des résultats** (par ex. sélectionner une équipe au clavier et basculer bon / faux / blanc).

---

## 4. Contenu du quizz

### Source
Le contenu est préparé à plusieurs dans un **tableur Google Sheets**, puis exporté en **CSV** (ou TSV). L'application doit importer ce fichier **sans retouche manuelle**.

### Format de l'onglet « Questions » (colonnes, dans cet ordre)
| Colonne | Contenu | Obligatoire |
|---|---|---|
| `Manche` | Libellé de la manche, préfixé par son numéro (« 1. 🌍 Tour du monde, ou presque ») | oui |
| `N°` | Numéro de la question dans la manche | oui |
| `Niveau` | Facile / Moyen / Difficile | non |
| `Question` | Énoncé | oui |
| `A`, `B`, `C`, `D` | Les 4 propositions | oui (sauf départage) |
| `Bonne réponse` | A, B, C ou D | oui (sauf départage) |
| `Anecdote à raconter` | Texte affiché après révélation | non |
| `Source(s)` | Notes / URLs, **affichées en régie uniquement** | non |
| `Statut` | À proposer / Proposée / À retravailler / Validée / Rejetée | oui |
| `Proposée par` | Prénom | non |
| `Commentaires` | Notes internes, jamais affichées | non |

- Par défaut, **seules les lignes au statut « Validée »** sont importées. Ce filtre doit être réglable.
- Les **questions de départage** sont les lignes dont la manche commence par « ➕ Départage ». Le `N°` donne leur ordre (1, puis 2 en réserve…). Leur réponse est un **nombre**. Dans le tableur actuel, la colonne `Bonne réponse` n'accepte que A/B/C/D : le nombre est donc écrit en tête de l'anecdote (« Réponse : 330 m. … »). Le format définitif est à trancher pendant la conception (voir questions ouvertes).
- Le texte contient des **émojis, des guillemets français « », des points médians (écriture inclusive : élu·es) et des caractères accentués** : l'encodage doit être UTF-8 de bout en bout.
- Les propositions peuvent être longues (jusqu'à environ 80 caractères) et doivent rester lisibles sur 4 lignes ou en grille 2×2.

### Format de l'onglet « Manches » (optionnel, pour la configuration)
`#`, `Manche`, `Ton`, `Questions`, `Points`, `Durée`, `Pistes / cadrage`.

Dans le tableur, la colonne `Points` est aujourd'hui écrite pour des humain·es : `1` pour les manches normales, `+2 / −1` pour la finale (l'ardoise blanche vaut toujours 0). L'application a besoin d'un **barème structuré par manche** : points pour une bonne réponse, pour une mauvaise réponse, pour une ardoise blanche. Le format reste à trancher (voir questions ouvertes).

### Exemple de lignes (CSV)
```csv
Manche,N°,Niveau,Question,A,B,C,D,Bonne réponse,Anecdote à raconter,Source(s),Statut,Proposée par,Commentaires
"1. 🌍 Tour du monde, ou presque",1,Moyen,Quelle est la capitale de l'Australie ?,Sydney,Canberra,Melbourne,Kangourouville,B,"Piège classique : Sydney est la plus grande ville, mais pas la capitale.",https://fr.wikipedia.org/wiki/Canberra,Validée,Alex,
2. 🐾 Petites bêtes,3,Facile,Combien de pattes a une araignée ?,6,8,10,"Ça dépend de son humeur, « comme les participant·es »",B,"Les insectes en ont 6, les araignées 8 : ce ne sont pas des insectes !",,Validée,Sam,
"5. 🔥 La finale qui pique",2,Moyen,En quelle année a-t-on marché sur la Lune pour la première fois ?,1965,1969,1972,"2001, « l'Odyssée de l'espace »",B,,,À retravailler,Alex,Ajouter une anecdote et une source
➕ Départage,1,Difficile,"Quelle est la hauteur de la tour Eiffel, en mètres ?",,,,,,"Réponse : 330 m (antennes comprises).",https://fr.wikipedia.org/wiki/Tour_Eiffel,Validée,Sam,Réponse chiffrée : la plus proche gagne
```

Remarques sur cet exemple (contenu fictif) :
- Un champ qui contient une virgule doit être entre guillemets (`"1. 🌍 Tour du monde, ou presque"`). L'export Google Sheets le fait automatiquement, mais l'import doit le gérer.
- La 3ᵉ ligne n'est pas au statut « Validée » : elle doit être ignorée par l'import par défaut.
- La ligne de départage n'a pas de propositions ni de `Bonne réponse` : le nombre est en tête de l'anecdote.

### Configuration d'un quizz (en plus des questions)
- Titre et sous-titre, logo ou visuel d'accueil (optionnel).
- Thème visuel : couleurs, polices. Prévoir au moins un thème par défaut festif et lisible.
- Durée du chrono par défaut, avec possibilité de la régler par manche.
- Barème par manche : points pour une bonne réponse, une mauvaise réponse et une ardoise blanche (par défaut +1 / 0 / 0 ; pour la finale du premier quizz, +2 / −1 / 0).
- Sons on/off.
- Ordre des manches et des questions (celui du fichier par défaut).

---

## 5. Contraintes

### Environnement le jour J (contraintes fortes)
- **Pas de connexion Internet fiable** dans la salle. L'application doit fonctionner **100 % hors ligne** une fois installée et lancée : aucune ressource chargée depuis un CDN au moment du jeu (polices et sons embarqués).
- Matériel : **un ordinateur portable** relié à un vidéoprojecteur (écran étendu). La régie se fait dans un onglet sur ce même portable. Piloter depuis un téléphone ou une tablette reste une évolution possible, hors MVP.
- Mise en route **en moins de 2 minutes** par une personne peu technique : une commande ou un double-clic, puis deux fenêtres (Public sur le projecteur, Régie sur le portable).
- **Robustesse** : si une fenêtre est rechargée ou si le navigateur plante, on reprend **là où on en était** (question en cours, scores, équipes). L'état doit être persisté.
- Le PDF reste la solution de secours. Un **export imprimable** (fiches de questions et réponses pour les animateur·ices, feuille de scores vierge pour la régie, en cas de panne) serait un vrai plus.

### Qualité
- Interface **en français**. Les textes de l'application sont rédigés en **écriture inclusive** (animateur·ices, participant·es, gagnant·es…).
- Lisibilité à distance : tailles de police généreuses, fort contraste, pas d'information portée uniquement par la couleur, ce qui compte notamment pour la bonne réponse.
- Fonctionne sur un navigateur récent (Chrome, Firefox, Safari), en plein écran.
- Code simple et maintenable par une personne seule. Peu de dépendances.

### Pistes techniques (à discuter, non imposées)
- **MVP le plus simple** : une application web statique avec deux vues, `/public` et `/regie`, ouvertes dans deux fenêtres du même navigateur sur le même ordinateur. La synchronisation passe par `BroadcastChannel` ou `localStorage`, sans serveur.
- **Évolution** : un petit serveur local (par ex. Node + WebSocket) pour piloter depuis un téléphone sur le réseau local, ou en partage de connexion.
- L'import CSV se fait côté client, par glisser-déposer du fichier exporté de Google Sheets.
- Tests automatisés au moins sur l'import CSV (cas réels : émojis, guillemets, virgules dans les champs, lignes vides, statuts) et sur le calcul des scores (barèmes avec points négatifs, ardoise blanche, scores négatifs, corrections).

---

## 6. Périmètre

### MVP (indispensable pour le 11/12/2026)
- [ ] Import du CSV « Questions » avec filtre sur le statut « Validée ». Message clair en cas d'erreur (ligne, colonne).
- [ ] Création et renommage des équipes.
- [ ] Vue Public : accueil, titre de manche, question, chrono, réponse révélée, anecdote, scores, podium.
- [ ] Vue Régie : navigation, chrono, révélation, saisie des points par équipe, correction, aperçu.
- [ ] Barème par manche (bonne réponse / mauvaise réponse / ardoise blanche), avec points négatifs et saisie bon / faux / blanc par équipe.
- [ ] Persistance de l'état et reprise après rechargement.
- [ ] Fonctionnement hors ligne sur un seul ordinateur à deux écrans.
- [ ] Raccourcis clavier en régie.

### Souhaitable (si le temps le permet)
- [ ] Départage numérique : une ou plusieurs questions enchaînées tant qu'il y a égalité, saisie des réponses des équipes ex æquo, calcul de l'écart absolu, affichage du classement.
- [ ] Export imprimable : fiches animateur·ices et feuille de scores.
- [ ] Sons (fin de chrono, révélation, podium).
- [ ] Thèmes visuels configurables.
- [ ] Régie sur téléphone via le réseau local.

### Hors périmètre
- Réponses des équipes sur leurs propres téléphones (le principe, ce sont les ardoises !).
- Comptes utilisateur, hébergement en ligne, base de données distante.
- Buzzer, points de rapidité.
- Édition des questions dans l'application : le contenu reste géré dans le tableur.

---

## 7. Critères de réussite

- Une personne qui découvre l'outil lance un quizz de 30 questions en moins de 2 minutes, à partir du CSV exporté du tableur.
- Pendant toute la partie, le public ne voit jamais la bonne réponse avant la révélation.
- Si on recharge l'une des deux fenêtres, la partie continue avec les mêmes scores.
- Le quizz complet (5 manches, 8 équipes) se joue en environ 45 minutes sans que l'outil ralentisse l'animation : chaque action de régie demande au plus 1 ou 2 clics ou touches.
- Un deuxième quizz, sur un autre thème, se prépare en changeant uniquement le CSV et la configuration, sans modifier le code.

---

## 8. Questions ouvertes à trancher pendant la conception

1. Comment représenter la réponse numérique des questions de départage dans le CSV : accepter un nombre dans `Bonne réponse` (en assouplissant la validation du tableur), ajouter une colonne dédiée, ou lire « Réponse : … » en tête de l'anecdote ?
2. La configuration du quizz (titre, thème, barèmes) passe-t-elle par un fichier (JSON/YAML), par l'onglet « Manches » importé, ou par un écran de réglages ? Si l'onglet « Manches » est importé, faut-il trois colonnes de barème (`Bonne réponse`, `Mauvaise réponse`, `Ardoise blanche`) ou analyser la notation `+2 / −1` ?
3. Comment rendre la saisie des résultats assez rapide pour la personne en régie, qui enchaîne aussi les questions : état par défaut (« faux » ou « non saisi »), saisie au clavier, saisie groupée (« toutes les équipes ont bon sauf… ») ?
4. Quel format de distribution : un dossier à ouvrir dans le navigateur, une commande `npx`, une application de bureau ?
5. Faut-il pouvoir afficher une image par question (photo d'un lieu, d'une personne) ? Si oui, comment la référencer depuis le tableur ?
