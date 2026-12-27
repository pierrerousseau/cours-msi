# cours-msi


# usage local

## Installer reveal.js

Node.js 22.12 ou plus récent est nécessaire.

    $ npm install

## Lancer le serveur de dev

    $ npm start

## Créer le pdf de cours

    $ pandoc -r markdown_github -o cours/cours.pdf cours/cours.md

Puis se rendre sur http://localhost:8000/