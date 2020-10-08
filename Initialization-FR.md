# Initialisation

Maintenant que tarteaucitron est installer, il va falloir l'initialiser afin de pouvoir l'utiliser.

Pour ce faire, crée un nouveau fichier js (tarteaucitronInit.js pour l'exemple) et appelé le juste après le fichiers tarteaucitron.js :

Si vous avez utilisez github :
```
<script type="text/javascript" src="/assets/tarteaucitron.js-(version)/tarteaucitron.js"></script>
<script type="text/javascript" src="/assets/js/tarteaucitronInit.js"></script>
```
Et si vous avez utilisez le CDN :
```
<script type="text/javascript" src="https://cdn.jsdelivr.net/gh/AmauriC/tarteaucitron.js@20200910/tarteaucitron.min.js"></script>
<script type="text/javascript" src="/assets/js/tarteaucitronInit.js"></script>
```

L'initialisation se feras dans le nouveau fichier qui vient d'être crée, pour sa, copier/coller le code suivant : 
```
tarteaucitron.init({
    "privacyUrl": "", /* URL de la politique de confidentialité */

    "hashtag": "#tarteaucitron", /* Ouvrez le panneau avec ce hashtag */
    "cookieName": "tarteaucitron", /* Nom du cookie */

    "orientation": "middle", /* Postion de la bannière (top - bottom) */
    "showAlertSmall": true, /* Afficher la petite bannière en bas à droite */
    "cookieslist": true, /* Afficher la liste des cookies */

    "adblocker": false, /* Afficher une alerte si un adblocker est détécté */
    "DenyAllCta" : true, /* Afficher un boutton pour refuser tous les cookies */
    "AcceptAllCta" : true, /* Afficher un boutton pour accepter tous les cookies (quand highPrivacy est true) */
    "highPrivacy": true, /* Désactiver l'auto consentement */
    "handleBrowserDNTRequest": false, /* Si l'utilisateur à activer Do Not Track, interdire tout les cookies */

    "removeCredit": false, /* Supprimer le lien de crédit - laissez le pour nous soutenir ;) */
    "moreInfoLink": true, /* Afficher le lien "plus d'info) */
    "useExternalCss": false, /* Si c'est faut, le fichier tarteaucitron.css par défaut sera charger */

    //"cookieDomain": ".my-multisite-domaine.fr", /* Cookie partagé pour le site Web du sous-domaine */

    "readmoreLink": "/cookiespolicy", /* Changer le lien par défaut "en savoir plus" pointant vers tarteaucitron.io */
    
    "mandatory": false /* Afficher un message sur les cookies obligatoires */
});
```

Et voilà, tarteaucitron est initialisé !

Si vous ne voyez aucune interface sur votre site c'est normale, par défaut tarteaucitron ne s'affiche pas si on ne lui indique aucun service à gérer.


***
_[Page Prècedente](https://github.com/AmauriC/tarteaucitron.js/wiki/Set-up-npm-FR)_ - _[Page suivante](https://github.com/AmauriC/tarteaucitron.js/wiki/Adding-integrated-service-FR)_