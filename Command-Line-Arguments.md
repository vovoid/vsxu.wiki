Program | Argument | Description 
------------ | ------------- | -------------
Player | -p X,Y | Window position
Player | -f | Enable fullscreen (the video mode will change)
Player | -s _Wide_x_Height_ | Set the fullscreen resolution or window size in pixel, 1920x1080 for example
Player | -b | Borderless window, cannot be used with -f
Player | -bl | Borderless window, cannot be used with -f
Player | -d _ID_ | Shows a borderless window on the given display unless -f is used
Player | -dq | Prints how many dispalys are available and exit, the ID is a value between 1 and number of displays
Player | -audio_input_device _ID_ | Select an audio source by its ID
Player | -dp | Disable automatically changing visuals
Player | -rs | Enable sequential visual progression
Player | -pl | Preload all visuals on startup
Player | -console | Open up an external debug console
Player/Artiste | -gl_debug | Enable Nvidias OpenGL debug callback
Artiste | -ff | Start the preview in fullwindow mode (same as Ctrl+F)