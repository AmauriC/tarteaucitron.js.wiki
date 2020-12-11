# L'objet user

Il peut parfois être fastidieux d'accéder à des variables externes à tarteaucitron dans tarteaucitron ou au contraire d'accéder à des variables internes à tarteaucitron à l'extérieur de tarteaucitron (ça fait beaucoup de tarteaucitron).

L'objet user est là pour ça, il permet de rendre des variables accessibles à la fois par tarteaucitron et à la fois par le reste du code.

Cela est utile, par exemple lorsque votre faîte appelle à un script avec la fonction tarteaucitron.AddScript() et que vous devez fournir un paramètre dans l'URL de ce script.

Si pour une raison quelconque ce paramètre et stocker dans une variable à l'extérieur de tarteaucitron, vous pouvez tout simplement stocker cette variable dans l'objet user comme ceci :

```
tarteaucitron.user = myVar;
```

Cette variable sera maintenant accessible aussi bien à l'extérieur qu'à l'intérieure du code tarteaucitron via ```tarteaucitron.user.myVar```

***

_[Page Prècedente](https://github.com/AmauriC/tarteaucitron.js/wiki/Custom-service-deny-FR)_