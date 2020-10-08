# Add an integrated service to tarteaucitron

To add a service already integrated with tarteaucitron, go to [this link](https://tarteaucitron.io/en/install/), click on :
_Free manual installation -> Next step_,  and search for the desired service.

Once the service is found, click on "Install" and follow the steps indicated, and that's it! your service will be active :)

### Note :

For each service, you will be told that you must add code specific to tarteaucitron, example for google fonts:
```
<script type="text/javascript">
   tarteaucitron.user.googleFonts = 'families';
   (tarteaucitron.job = tarteaucitron.job || []).push('googlefonts');
</script>
```

For the sake of clarity, if you have created a file to do the initialization of tarteaucitron (tarteaucitronInit.js), then I recommend that you put this code afterwards to avoid lengthy scripts in the HTML.

If the service you want to use is not present in the default services then I invite you to follow [this link](https://github.com/AmauriC/tarteaucitron.js/wiki/Custom-service-init-EN) for some find out more about creating a personalized service

***
_[Previous page](https://github.com/AmauriC/tarteaucitron.js/wiki/Initialization-EN)_ - _[Next page](https://github.com/AmauriC/tarteaucitron.js/wiki/Custom-service-init-EN)_
