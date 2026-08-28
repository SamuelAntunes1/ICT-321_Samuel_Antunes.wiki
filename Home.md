<html><body>
<!--StartFragment--><html><head></head><body><h1>API Node.js / Express</h1><h2>Présentation</h2><p>Ce projet consiste à développer une API REST avec <strong>Node.js</strong> et <strong>Express</strong> dans le cadre du module I321 — Programmer des systèmes distribués.</p><p>Cette première étape consiste à mettre en place le squelette de l'API, sa structure et ses premières routes.</p><h2>Technologies utilisées</h2><ul><li><p>Node.js <code>v24.19.0</code></p></li><li><p>npm <code>11.17.0</code></p></li><li><p>Express <code>5.2.1</code></p></li><li><p>JavaScript</p></li><li><p>Git / GitHub</p></li></ul><h2>Fonctionnalités actuelles</h2><p>L'API permet actuellement de :</p><ul><li><p>démarrer un serveur Express ;</p></li><li><p>utiliser des variables d'environnement ;</p></li><li><p>retourner un message depuis la route principale ;</p></li><li><p>récupérer une liste d'utilisateurs ;</p></li><li><p>organiser les routes et la logique métier dans des fichiers séparés.</p></li></ul><h2>Routes disponibles</h2>
Méthode | Route | Description
-- | -- | --
GET | / | Vérifier que l'API fonctionne
GET | /api/users | Récupérer les utilisateurs

<h2>Démarrage</h2><p>Installer les dépendances :</p><pre><code class="language-bash">npm install
</code></pre><p>Démarrer le serveur :</p><pre><code class="language-bash">node server.js
</code></pre><p>L'API est disponible par défaut sur :</p><pre><code class="language-text">http://localhost:3000
</code></pre></body></html><!--EndFragment-->
</body>
</html>