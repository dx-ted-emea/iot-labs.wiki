# Questions we often encounter

Camera error 'No UART Response...'
When using the tessel with the Camera module and additional module you may receive an error: 'No UART Response...'

The reason is that when you import the camera module, it sets a timeout to know when the camera hardware has taken too long to respond. to solve this issue increase this timeout as explained in:
https://github.com/tessel/camera-vc0706/issues/30
