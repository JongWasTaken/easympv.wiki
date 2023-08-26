# Introduction
easympv allows you to add custom data, such as entries to the shader and colorpreset selection menus.  
Edit the file `easympv.json` located in the mpv config root directory (open via `Menu -> Preferences -> Open config folder`) to make changes.  
After you finish editing the file, select `Menu -> Preferences -> Reload config` to see your changes.  
If that does not work, select `Menu -> Preferences -> Development Options -> Restart mpv in place`.  
  
easympv already uses such a file [internally](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/Presets.json), so you can use that as an example.  

> :warning: **Important**: Once generated, `easympv.json` will not be written to by easympv.  
This means that _if_ more keys are supported in the future, you will either have to add those yourself or remove the file completely to generate it again. 

# Structure
easympv will generate a basic `easympv.json` file if it does not exist already.

By default, its contents look like this:
```
{
    "_comment": "This file is intended to be edited by the user. See https://github.com/JongWasTaken/easympv/wiki/Presets for more information.",
    "shadersets": {},
    "colorpresets": {},
    "fileextensions": [],
    "images": []
}
```
`_comment` will not be read by easympv, its purpose is just to link the reader to this page.  
`shadersets` is where you can add new shader sets. See below for more information.  
`colorpresets` is where you can add new color presets. See below for more information.  
`fileextensions` lets you whitelist file extensions that can be selected with the File Browser. See below for more information.  
`images` lets you register more images to the ImageOSD module. You should probably ignore it.  

# Adding shader sets

The basic structure is just this:  
`"NAME_OF_SHADER_SET": ["FILE1","FILE2","FILEn..."]`  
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
Where `NUMBER` can be both a positive or negative decimal number.  
  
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

# Whitelisting file types
easympv already ships with a list of all mpv-supported file types (probably).  
If you find one missing, you can use this to add it.  
In that case, i would appreciate if you could open an issue so that i can add the file type to easympv properly.  
  
Example:  
```
    "fileextensions": [
        { "type": "audio", "name": "AC-3 Audio", "extension": ".ac3" },
    ]
```

`type` should be one of these four values: `video`,`audio`,`image`,`subtitle`.  
`name` is just the pretty name of the file extension, and can technically be left empty (but not removed).  
`extension` is the actual file extension. Don't forget the dot!  

For more examples, as well as a list of all currently supported file types, check the internally used [`Presets.json`](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/Presets.json).

# Adding images
_(You probably shouldn't add any images.)_

Example:
```
...
    "images": [
        {
            "file": "4warning.bmp",
            "height": 82,
            "offset": 122,
            "width": 90
        }
    ]
...
```
  
`file` is the filename in `~~/images/`.  
`height`, `width` and `offset` can be omitted if unknown. In that case easympv will attempt to use system tools to get them, which might fail.  

For more examples, check the internal [`Presets.json`](https://github.com/JongWasTaken/easympv/blob/master/scripts/easympv/Presets.json).
