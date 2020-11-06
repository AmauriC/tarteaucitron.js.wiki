# Installation avec github

Afin d'installer tarteaucitron la première étape et de télécharger la dernière version sur le repo github.

Pour ça, suivez [ce lien ](https://github.com/AmauriC/tarteaucitron.js/releases) ou alors depuis le [site officiel](https://tarteaucitron.io/) suivez le chemin suivant :
Guide d'installation -> Installation manuelle gratuite -> GitHub

Cliquer ensuite sur le fichier "Source code" de la version la plus récente (ou de la version voulue) afin de le télécharger.

__

Une fois l'archive téléchargée vous pouvez l'extraire ou vous voulez dans votre projet, vous aurez alors un dossier s'appeler tarteaucitron.js-(version).

Le dossier se présente comme ceci (pour la version actuelle 1.5) :

> 📁tarteaucitron.js-1.5

> → 📁css

> → 📁lang

> → 📄.gitignore

> → 📄advertising.js

> → 📄LICENSE

> → 📄package.json

> → 📄README.md

> → 📄tarteaucitron.js

> → 📄tarteaucitron.services.js


_*Pour cet exemple, le dossier tartaucitron est placé dans le dossier assets du projet._

Dans la balise ```<head></head>``` de votre HTML ajouter cette ligne : 
```
<script type="text/javascript" src="/assets/tarteaucitron.js-1.5/tarteaucitron.js"></script>
```

Maintenant que tarteaucitron est installé, la prochaine étape sera [l'initialisation](https://github.com/AmauriC/tarteaucitron.js/wiki/Initialization-FR).

##  SUITE OPTIONNEL :

### tarteaucitron.services.js

tarteaucitron comprend des services déjà intégrés, ce qui nous permet de ne pas avoir à les créer pour gérer nos cookies.

Les services déjà intégrés : https://tarteaucitron.io/fr/install/

Ces services pré-enregistrés sont présents dans tarteaucitron.services.js, afin d'alléger le code vous pouvez donc y supprimer les services que vous n'utilisez pas ;)

### Chemin de tarteaucitron.js-1.5

Par défaut le fichier tarteaucitron.js cherche les fichiers annexes (css, lang, advertising.js, ...) dans son dossiers courant, si vous souhaitez déplacer le fichier tarteaucitron.js dans un autre dossier ou si pour une autre raison quelconques vous obtenez l'erreur :
```
tarteaucitron.js:1488 GET "chemin erroné"/lang/tarteaucitron.fr.js?v=20200730 net::ERR_ABORTED 404 (Not Found)
```

Vous pouvez corriger cela en indiquant le chemin du dossier tarteaucitron.js-(folder) grâce à la variables tarteaucitronForceCDN.

Ajouter à la ligne 1 de tarteaucitron.js :
```tarteaucitronForceCDN = 'votrechemin/tarteaucitron.js-(folder)'```

***
_[Page Prècedente](https://github.com/AmauriC/tarteaucitron.js/wiki/Home-FR)_ - _[Page suivante](https://github.com/AmauriC/tarteaucitron.js/wiki/Set-up-CDN-FR)_