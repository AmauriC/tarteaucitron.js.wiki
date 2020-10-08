# Ajouter un service intégré à tarteaucitron

Pour l'ajout d'un service déjà intégré à tarteaucitron, rendez-vous sur [ce lien](https://tarteaucitron.io/fr/install/), cliquer sur : _Installation manuelle gratuite -> Next step,_ et chercher le service voulu.

Une fois le service trouvé, cliqué sur "Installer" et suivez les étapes indiquez, et c'est tout ! votre service sera actif :)

### Note :

Pour chaque service, il vous sera indiqué que vous devez ajouter du code propre à tarteaucitron, exemple pour google fonts :
```
<script type="text/javascript">
   tarteaucitron.user.googleFonts = 'families';
   (tarteaucitron.job = tarteaucitron.job || []).push('googlefonts');
</script>
```

Pour des raisons de clarté, si vous avez créé un fichier pour faire l'initialisation de tarteaucitron (tarteaucitronInit.js), alors je vous recommande de mettre ce code à la suite afin d'éviter les scripts à rallonge dans le HTML.

Si le service que vous voulez utiliser n'est pas présent dans les services par défaut alors je vous invite à suivre [ce lien](https://github.com/AmauriC/tarteaucitron.js/wiki/Custom-service-init-FR) pour en savoir plus sur la création de service pérsonnalisé

***
_[Page Prècedente](https://github.com/AmauriC/tarteaucitron.js/wiki/Initialization-FR)_ - _[Page suivante](https://github.com/AmauriC/tarteaucitron.js/wiki/Custom-service-init-FR)_
