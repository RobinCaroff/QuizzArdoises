# QuizzArdoises

Application web hors ligne pour animer un quizz en salle : les équipes répondent sur des ardoises (A, B, C, D), sans buzzer ni prime à la rapidité. Un écran « Public » est projeté et un écran « Régie » sert au pilotage (chrono, révélation des réponses, scores).

## Statut

🚧 En construction, développé avec [GSD Core](https://github.com/open-gsd/gsd-core).

## Documentation

- Besoin et périmètre : [docs/CONTEXTE-quizz-ardoises.md](docs/CONTEXTE-quizz-ardoises.md)
- Règles pour les agents de code : [AGENTS.md](AGENTS.md)
- Planification GSD : `.planning/`

## Démarrage

À compléter quand la première version sera prête.

## Format des questions

Un CSV exporté de Google Sheets, au format décrit dans le document de contexte. Exemple fictif : [examples/questions-exemple.csv](examples/questions-exemple.csv).

Le contenu réel d'un quizz ne doit pas être versionné : place-le dans `private/` (ignoré par git).
