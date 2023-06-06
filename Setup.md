## Introduction
_`easympv Initial Setup - Page 1`_  
  
You pressed `h` on your keyboard and now you are seeing this webpage.  
Every menu has a section like this, and its purpose is to explain certain menu options better without showing a wall of text over your favorite TV show.  
Unfortunately, there is nothing to explain for this menu! Just select `Continue` for now. 

## Choosing default settings
_`easympv Initial Setup - Page 2`_  
  
As of writing, only 3 options are available to change:

### Performance Preset
While the selectable values should be self-explanatory, it might be a good idea to touch on what they actually do.  
Essentially, `mpv.conf` values get edited according to your selection. Affected config keys are:  
`scale`,`cscale`,`dscale`,`tscale`,`deband`,`demuxer-mkv-subtitle-preroll`,`sigmoid-upscaling`,`correct-downscaling` and `video-sync`
### Default Audio Language & Default Subtitle Language
These two are basically the same and should be self-explanatory. More languages might get added in the future (which essentially means "if somebody asks for it").

## Finishing up
And that is it!  
Important to know: Your selections are not actually saved UNTIL you select `Finish` here!  
Also, all those settings only apply to mpv itself, not easympv. To see easympv-specific settings,  
open the `Main menu` (by default the `M` key or `Middle Mouse Button`) and select `Preferences` and then `Configuration`.