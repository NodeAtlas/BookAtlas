# BookAtlas #

Version : 1.0.1

NodeAtlas : 3.0.0

**Pour une version internationale de ce README.md, [voir plus bas](#international-version).**



## Avant-propos ##

BookAtlas est un exemple de site web Node.js développé avec [NodeAtlas](https://node-atlas.js.org/).

Il peut vous servir d'inspiration pour créer vos propres sites !

Pour mieux comprendre l'architecture JavaScript du site, [vous pouvez lire cet article](https://blog.lesieur.name/structurer-le-javascript-de-son-site-avec-ou-sans-framework/).



## Lancer le site en local ##

Pour lancer le site en local, installez les dépendances du projet. NodeAtlas 3.0.0 est déclaré dans `package.json` :

```bash
npm install
```

Puis lancez le serveur de développement :

```bash
npm start
```

Cette commande exécute `server.na`, qui démarre NodeAtlas avec `webconfig.json`.

Le site est accessible à l'adresse suivante :

- *http://localhost:7775/*

NodeAtlas 3.0.0 nécessite Node.js `^20.19.0`, `^22.13.0` ou `>= 24`.



## Mêmes fichiers, configuration différente ##

Vous pouvez lancer ce projet avec un autre fichier de configuration.

`webconfig.production.json` doit être créé manuellement. Il peut s'agir d'une copie de `webconfig.https.json` :

```bash
cp webconfig.https.json webconfig.production.json
```

Dans cette copie, remplacez `_emailAccountAuth` par votre adresse e-mail. Remplacez aussi `_passwordAccountAuth`. Le mot de passe actuel de `webconfig.https.json` est `bépo` : ne le conservez pas.

Générez l'empreinte SHA-1 de votre mot de passe avec :

```bash
node sha1-generator.js "votre mot de passe"
```

Copiez la valeur affichée dans `_passwordAccountAuth`. Ce fichier ne doit pas être commité : il contient votre identifiant et l'empreinte de votre mot de passe.

Depuis la racine du dépôt :

```bash
npm run prod
```

Cette commande exécute `www.lesieur.name.na`, qui démarre NodeAtlas avec `webconfig.production.json`.

La connexion se fait sur la page `/espace-membres/` :

- *http://localhost:7775/espace-membres/*

Saisissez l'adresse e-mail indiquée dans `_emailAccountAuth` et le mot de passe en clair choisi plus haut.

Vous pouvez aussi viser un autre webconfig, par exemple `webconfig.https.json` :

```bash
npx node-atlas --webconfig webconfig.https.json
```



## Exemple en ligne ##

Vous pouvez voir ce dépôt en fonctionnement à l'adresse : [https://www.lesieur.name/](https://www.lesieur.name/).



-----



## International Version ##

Version: 1.0.1

NodeAtlas: 3.0.0

### Overview ###

BookAtlas is an example of a Node.js website developed with [NodeAtlas](https://node-atlas.js.org/english/).

You can use it as inspiration to create your own websites!

To better understand the JavaScript architecture of the website, [you can read this article](https://blog.lesieur.name/structurer-le-javascript-de-son-site-avec-ou-sans-framework/).



### Run the website locally ###

To run the website locally, install the project dependencies. NodeAtlas 3.0.0 is declared in `package.json`:

```bash
npm install
```

Then start the development server:

```bash
npm start
```

This command runs `server.na`, which starts NodeAtlas with `webconfig.json`.

The website is available at the following address:

- *http://localhost:7775/*

NodeAtlas 3.0.0 requires Node.js `^20.19.0`, `^22.13.0`, or `>= 24`.



### Same files, different configuration ###

You can start this project with another configuration file.

`webconfig.production.json` must be created manually. It can be a copy of `webconfig.https.json`:

```bash
cp webconfig.https.json webconfig.production.json
```

In this copy, replace `_emailAccountAuth` with your email address. Also replace `_passwordAccountAuth`. The current password in `webconfig.https.json` is `bépo`: do not keep it.

Generate the SHA-1 fingerprint of your password with:

```bash
node sha1-generator.js "your password"
```

Copy the printed value into `_passwordAccountAuth`. This file must not be committed: it contains your identifier and your password fingerprint.

From the repository root:

```bash
npm run prod
```

This command runs `www.lesieur.name.na`, which starts NodeAtlas with `webconfig.production.json`.

Sign-in is on the `/espace-membres/` page:

- *http://localhost:7775/espace-membres/*

Enter the email address set in `_emailAccountAuth` and the plain password chosen above.

You can also target another webconfig, for example `webconfig.https.json`:

```bash
npx node-atlas --webconfig webconfig.https.json
```



### Online example ###

You can see this repository running at: [https://www.lesieur.name/](https://www.lesieur.name/).
