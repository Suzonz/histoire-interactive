# Histoire interactive

Une histoire dont vous êtes le héros, à jouer dans le terminal, écrite en JavaScript (Node.js) au début de ma formation de développeuse web.

Il fait beau, vous décidez d'aller vous balader… À chaque étape, vous choisissez ce que vous faites en tapant **1**, **2** ou **3**.
Vos choix vous mènent vers l'une des **15 fins** : certaines heureuses, d'autres beaucoup moins (et au moins une avec des chats).

Le jeu compte les fins que vous avez déjà découvertes et vous propose de rejouer pour les trouver toutes.

Le jeu est en français.

## Jouer

Il faut [Node.js](https://nodejs.org/).

```bash
git clone https://github.com/Suzonz/histoire-interactive.git
cd histoire-interactive
npm install prompt-sync
node server.js
```

Appuyez sur **Entrée** pour faire avancer le texte, et tapez le numéro de votre choix quand on vous le demande.

## Les fichiers

- `server.js` : la version la plus récente, avec une fonction par fin
- `main.js` : la première version, toute l'histoire dans une seule boucle

## Ce que j'ai pratiqué

- Variables, conditions et boucles `while`
- Fonctions (une par fin)
- Tableaux, pour retenir les fins déjà trouvées
- Lecture des réponses du joueur dans le terminal avec `prompt-sync`
