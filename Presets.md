easympv allows you to add custom entries to the shader and colorpreset selection menus.  
Edit the file `easympv.json` located in the mpv config root directory (open via `Menu -> Preferences -> Open config folder`) to make changes.  
After you finish editing the file, select `Menu -> Preferences -> Reload config` to see your changes (restart mpv if that does not work).  
  
easympv already uses such a file [internally](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/Presets.json), so you can use that as an example.  

# Structure
easympv will generate a basic `easympv.json` file if it does not exist already.

By default, its contents look like this:
```
{
    "_comment": "For more information please visit the wiki: https://github.com/JongWasTaken/easympv/wiki/Presets",
    "colorpresets": {},
    "images": [],
    "shadersets": {}
}
```
`_comment` will not be read by easympv, its purpose is just to link the reader to this page.  
`colorpresets` is where you can add new color presets. See below for more information.  
`images` lets you register more images to the ImageOSD module. You should probably ignore it.  
`shadersets` is where you can add new shader sets. See below for more information.

# Adding shader sets

The basic structure is just this:  
`"NAME_OF_SHADER_SET": ["FILE1","FILE2","FILEN..."]`  
A named array containing the names of the shader files.  
  
The order of these filenames is the load order, or the order in which these shaders get applied.  
easympv expects these shader files to be located in `~~/shaders`, which essentially just means you need to create a folder named `shaders` next to `easympv.json`.  
  
For example, this is an internal shader set entry used in easympv:  
```
...
    "shadersets": {
        "Anime4K for HD and SD media (Worse, but less demanding)": [
            "Anime4K_Clamp_Highlights.glsl",
            "Anime4K_Restore_CNN_M.glsl",
            "Anime4K_Upscale_CNN_x2_M.glsl",
            "Anime4K_AutoDownscalePre_x2.glsl",
            "Anime4K_AutoDownscalePre_x4.glsl",
            "Anime4K_Upscale_CNN_x2_S.glsl"
        ],
    }
...
```
  
Or an entry with just a single shader file:  
```
...
    "shadersets": {
        "NNEDI3 (128 Neurons)": ["nnedi3-nns128-win8x6.hook"]
    }
...
```
  
Don't forget to seperate multiple entries with commas:
```
...
    "shadersets": {
        "KrigBilateral": ["KrigBilateral.glsl"],
        "Adaptive Sharpen": ["adaptive-sharpen.glsl", "KrigBilateral.glsl"],
        "A4K Denoiser": ["Anime4K_Upscale_Denoise_CNN_x2_L.glsl"],
        "FSRCNNX (High x16)": ["FSRCNNX_x2_16-0-4-1.glsl"],
        "SSimSuperRes": ["SSimSuperRes.glsl"],
        "NNEDI3 (128 Neurons)": ["nnedi3-nns128-win8x6.hook"],
        "NNEDI3 (256 Neurons)": ["nnedi3-nns256-win8x6.hook"]
    }
...
```
  
For more examples, check the internal [`Presets.json`](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/Presets.json).

# Adding color presets

The basic structure of a color preset looks like this:  
```
"NAME_OF_COLOR_PRESET": {
    "contrast": NUMBER,
    "brightness": NUMBER,
    "gamma": NUMBER,
    "saturation": NUMBER,
    "hue": NUMBER,
    "sharpen": NUMBER
}
```
Where `NUMBER` can be both a positive or negative float value.  
  
For example, this is an internal color preset entry used in easympv:  
```
...
    "colorpresets": {
        "Subtle depth enhancer (desat)": {
            "contrast": 6,
            "brightness": -2,
            "gamma": 0,
            "saturation": -4,
            "hue": 0,
            "sharpen": 0.6
        },
    }
...
```
  
For more examples, check the internal [`Presets.json`](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/Presets.json).

# Adding images
_(You probably shouldn't add any images.)_

Example:
```
...
    "images": [
        {
            "data": {
                "file": "4warning.bmp",
                "height": 82,
                "offset": 122,
                "width": 90
            }
        }
    ]
...
```
  
`file` is the filename in `~~/images/`.  
`height`, `width` and `offset` can be omitted if unknown. In that case easympv will attempt to use system tools to get them, which might fail.  
