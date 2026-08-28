<html><body>
<!--StartFragment--><html><head></head><body><h1>API Node.js / Express</h1><h2>Présentation</h2><p>Ce projet consiste à mettre en place une API REST avec <strong>Node.js</strong> et <strong>Express</strong>.</p><p>L'objectif est de construire progressivement une API organisée en plusieurs couches afin de séparer les routes, les contrôleurs, les entités et la configuration de la base de données.</p><h2>Technologies utilisées</h2><ul><li><p>Node.js <code>v24.19.0</code></p></li><li><p>npm <code>11.17.0</code></p></li><li><p>Express <code>5.2.1</code></p></li><li><p>JavaScript</p></li><li><p>Git / GitHub</p></li><li><p>MySQL (prévu pour la connexion à la base de données)</p></li></ul><h2>Fonctionnalités actuelles</h2><p>L'API possède actuellement :</p><ul><li><p>une route principale permettant de vérifier que l'API fonctionne ;</p></li><li><p>une route permettant de récupérer les produits ;</p></li><li><p>une configuration avec des variables d'environnement ;</p></li><li><p>une séparation entre l'application et le serveur ;</p></li><li><p>une organisation des routes dans des fichiers dédiés.</p></li></ul><h2>Routes disponibles</h2>
Méthode | Route | Description
-- | -- | --
GET | / | Vérifier que l'API fonctionne
GET | /api/products | Récupérer les produits

<h2>Démarrage</h2><p>Installer les dépendances :</p><pre><code class="language-bash">npm install
</code></pre><p>Lancer le serveur :</p><pre><code class="language-bash">node server.js
</code></pre><p>L'API est ensuite disponible sur :</p><pre><code class="language-text">http://localhost:3000
</code></pre><h2>Structure du projet</h2><pre><code class="language-text">├── .env
├── .gitignore
├── app.js
├── package-lock.json
├── package.json
├── server.js
│
├── config/
│   └── database.js
│
├── controllers/
│   └── productController.js
│
├── entities/
│   └── Product.js
│
└── routes/
    ├── router.js
    └── products.js
</code></pre></body></html><!--EndFragment-->
</body>
</html>