# Installation du module
Pour installer express le site [Express](https://expressjs.com/) a été utilisé.  
En suivant les instructions données, on commence par faire une initialisation d'un fichier Json avec la commande `npm init` puis on installe express.
```
npm install express
```  
Une fois installer, nous pouvons créer un fichier qui nous permettra d'être sûr que notre installation fonctionne. Dans un fichier que nous appellerons `app.js`, nous mettrons le code suivant : 
```
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
    res.send('Hello World!')
})

app.listen(port, () => {
    console.log(`Example app listening on port ${port}`)
})
```
Une fois sauvegarder, utiliser la commande `node app.js` qui devrait vous renvoyez `Example app listening on port 3000`.  
Rendez vous à l'adresse suivante http://localhost:3000/ et vous devriez voir le texte "Hello World!".
# Création d'un squelette
Express à un outil permettant la création rapide d'une structure, ou squelette, d'un projet. Il y a plusieurs manière de structurer son projet, mais cela permet d'avoir un exemple de départ. 
 
En suivant les instructions qu'on retrouve [ici](https://expressjs.com/en/starter/generator.html), il nous suffit d'utiliser la commande `npx express-generator` et d'accepter l'installation du module supplémentaire.  
Une fois la commande terminée, votre projet devrait avoir une infrastructure différente:
```
.
├── app.js
├── bin
│   └── www
├── package.json
├── public
│   ├── images
│   ├── javascripts
│   └── stylesheets
│       └── style.css
├── routes
│   ├── index.js
│   └── users.js
└── views
    ├── error.pug
    ├── index.pug
    └── layout.pug
```
Nous allons modifier cette structure de base pour l'adapter à nos besoins.
```
.
├── app.js
├── package.json
├── routes
│   ├── index.js
│   └── pizzas.js
├── controllers
|   ├── pizzasController.js
|   └── ingredientsController.js
├── middleware
|   └── errorHandler.js
├── models
└── .env
```
Nous voulons arriver à un résultat proche de celui-ci, cette infrastructure sera modifiée par la suite, mais nous avons déjà une bonne base. Pour notre projet, nous gérons un menu de pizzas.