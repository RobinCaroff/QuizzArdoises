# AGENTS.md

Application web de quizz « ardoises » pour soirées conviviales.
Le besoin complet est dans `docs/CONTEXTE-quizz-ardoises.md` : c'est la référence.

## Règles produit (non négociables)

- 100 % hors ligne le jour J : aucune ressource chargée depuis un CDN, polices et sons embarqués.
- Le public ne voit jamais la bonne réponse avant la révélation, ni les notes de régie.
- L'état de la partie est persisté : un rechargement reprend là où on en était.
- Barème par manche : bonne réponse / mauvaise réponse / ardoise blanche (finale : +2 / −1 / 0). Les scores peuvent être négatifs.
- Départage : réponse numérique, écart absolu le plus faible, questions enchaînées tant qu'il y a égalité.
- Le contenu vient d'un CSV exporté de Google Sheets (UTF-8, émojis, « », points médians, virgules dans les champs). On ne modifie pas le tableur pour s'adapter au code : c'est le code qui s'adapte.

## Langue et rédaction

- Interface en français, en écriture inclusive (animateur·ices, participant·es, gagnant·es).
- Le code, les noms de variables et les messages de commit peuvent être en anglais.

## Technique

- Le plus simple d'abord : application statique, peu de dépendances, maintenable par une personne seule.
- Tests automatisés obligatoires sur l'import CSV et sur le calcul des scores.
- Accessibilité : fort contraste, gros caractères, jamais d'information portée uniquement par la couleur.

## Données

- Ne jamais committer de vrai contenu de quizz : il va dans `private/` (ignoré par git). Le repo est public.
- Les tests et les démos utilisent `examples/questions-exemple.csv` (contenu fictif).

## Calendrier

- Go / no-go le 11/12/2026, répétition le 16/12/2026, première utilisation le 18/12/2026.
- Un PDF reste le plan par défaut : l'application est un bonus. Prioriser un MVP utilisable plutôt que des fonctionnalités en plus.
