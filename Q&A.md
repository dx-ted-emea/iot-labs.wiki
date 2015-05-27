# Commonly asked questions

### How can I easily generate a SAS (Signed Access Signature) to access my Eventhub?

There is a web tool available at [http://eventhubssasgenerator.azurewebsites.net](http://eventhubssasgenerator.azurewebsites.net) 

### I get 'Camera error 'No UART Response...' when using the tessel with the Camera module and additional module you may receive an error: 'No UART Response...'

The reason is that when you import the camera module, it sets a timeout to know when the camera hardware has taken too long to respond. to solve this issue increase this timeout as explained in:
https://github.com/tessel/camera-vc0706/issues/30

### I'm unable to connect to Climate Module, why?

Be aware that there are different revisions of the different modules. Make sure you require the correct packages to the revision of module you are using.