Regions define a set of [stone types](https://github.com/lilypuree/UnEarthed/wiki/Stone-Types) and generation parameters that are applied to Unearthed's underground generation. They are stored as JSON files within a data pack in the path `data/<namespace>/uedata/regions`. They can be put into subfolders and specified as `<subfolder-name>/<region>` if you need to organize.
## JSON Format
The region json object contains the following entries.

* **primary**: The settings for [primary generation](https://github.com/lilypuree/UnEarthed/wiki/Generation#primary-generation).  

  * **high**: Stone type used when primary noise is ***BELOW*** **high_bound**.  
  --------- This stone type will occur more frequently in higher y levels, hence the name.

  * **stratas**: List of stone types used between **high_bound** and **strata_bound**.  
  --------- Control the weights of each stone type by putting several entries together.

  * **base**: Stone type used between **strata_bound** and **deep_bound**.  
  
  * **deep**: Stone type used above **deep_bound**  
  --------- This stone type will occur more frequently in lower y levels.

  * **high_bound**: A float value between (-1, 1).

  * **strata_bound**: A float value between (-1, 1).

  * **deep_bound**: A float value between (-1, 1).

  * **strata_flatness**: A float value above 0, determines the inclination of strata.
  --------- A value of 0 generates completely vertical stratum

* **secondary**: The settings for [secondary generation](https://github.com/lilypuree/UnEarthed/wiki/Generation#secondary-generation).

  * **top_layer_types**: List of stone types used for the top layer.

  * **base**: Stone type used between the top and deep layers.

  * **deep**: Stone type used for blocks deeper than **deep_layer_depth** blocks from the surface

  * **top_layer_thickness**: Thickness of the top layer in whole numbers.

  * **deep_layer_depth**

* **tertiary**: List of stone types used for [tertiary generation](https://github.com/lilypuree/UnEarthed/wiki/Generation#tertiary-generation).

* **tertiary_cutoff**: A float value between (-1, 1). (Usually close to 1)  
  --------- Threshold used for tertiary generation. Lower values mean larger tertiary chunks.

* **unconformity_cutoff**: float value around (-1.2, 1.2).  
  --------- -1.2: mostly secondary generation / 1.2: mostly primary generation

## Comments

### Stone types
 Stone types can either be
* An empty string (i.e. `""`) : does not replace anything.
* A namespaced id of a stone type (i.e. `unearthed:phyllite`).

### Default values
* **high_bound**, **strata_bound**, **deep_bound** is -0.7, 0.1, 0.5 by default.  
  This will make highs and deeps generate in pockets, stratas in stripes, base stone type filling the rest.  
  Use the debug config to check how the noise looks like.
* **strata_flatness** is 0.6 by default.
* **tertiary_cutoff** is 0.992 by default.

## Example
```
{
  "primary": {
    "high": "unearthed:white_granite",
    "stratas": [
      "unearthed:slate",
      "unearthed:gabbro",
      "",
      "unearthed:granodiorite",
      "unearthed:phyllite",
      "unearthed:limestone"
    ],
    "base": "",
    "deep": "unearthed:slate",
    "high_bound": -0.7,
    "strata_bound": 0.1,
    "deep_bound": 0.5,
    "strata_flatness": 0.6
  },
  "secondary": {
    "top_layer_types": [
      "",
      "unearthed:conglomerate",
      "unearthed:siltstone",
      "unearthed:mudstone"
    ],
    "base": "",
    "deep": "unearthed:slate",
    "top_layer_thickness": 40,
    "deep_layer_depth": 100
  },
  "tertiary": [
    "unearthed:pillow_basalt",
    "unearthed:weathered_rhyolite",
    "unearthed:dolerite",
    {
      "base" : "unearthed:quartzite"
    }
  ],
  "tertiary_cutoff": 0.992,
  "unconformity_cutoff": 0
}
```


