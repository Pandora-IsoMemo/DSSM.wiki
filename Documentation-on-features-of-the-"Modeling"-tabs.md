This section collects model-related documentation on particular features. (It is not complete and will grow over time.)

# Left panel - data and model options

## Section "Smooth type" 

"Smooth type" is an option available for AverageR, TimeR and SpreadR models.

![image](https://github.com/Pandora-IsoMemo/iso-app/assets/16759098/60333edb-bdd7-4b5f-a20a-4531e3bc6b0a)

When using _planar_ smoothing the map is centered at the Atlantic by default, and it has borders at each side. When having data e.g. at the left and at the right border a model, by default, does not understand that the data is actually close to each other. This might result in estimates that are not consistent at the borders of a map. When having data from the Pacific this fact becomes quite relevant. In this situation, one can apply the option for "border correction for pacific" (1) in order to avoid inconsistencies.

### How does “border correction for pacific” work?

![image](https://github.com/Pandora-IsoMemo/iso-app/assets/16759098/a7d39de1-89bc-404f-9d06-9b529636c290)

Starting from an Atlantic-centered map (green) we do create duplicates at each of the borders and at the edges of the map. The duplicates contain the same data as in the original map (green). The maps to the left and to the right (yellow) are just shifted maps. The maps above and below (light and dark blue) are mirrored maps. By this, data at one edge of the map will “meet” with data from the respective other edge of the map.

The model calculation will run on the whole “big” map (the 3x3 map) without knowing about the borders in-between. The model does not know that data was duplicated on the 9 different sections of the map.

This approach works perfectly fine when Bayesian modelling is _not_ used. 

![image](https://github.com/Pandora-IsoMemo/iso-app/assets/16759098/4897f512-0130-4737-8166-03b2475f8ef0)

When applying Bayesian modelling with only little data and with too few iterations, the inherent randomness of Bayesian modelling will provide different estimates at the “inner borders” of the “big” map. This leads to estimates that do not match at the borders of the central (green) map, since we only show the central (green) map to visualize the estimates. But, this effect will disappear when the number of iterations is increased.

Why don’t we only shift the data? This would only catch the case if we have local data from the Pacific. If the data spreads along all longitudes, we still would have a border at the Atlantic. The above solution is more general.

For global data, the recommendation is to use “spherical” modelling where ever possible in order to avoid inconsistencies at the borders.

# Right panel - graphic options

## Section "Map Centering"

"Map Centering" is an option available for all models except AssignR.

The feature to center the map at the 0th (fig. 1) or at the 160th (fig. 2) meridian just displays another section of the world map. We chose the 160th meridian instead of the 180th meridian to avoid Africa and Europe to be cut at the borders of the map.

![image](https://github.com/Pandora-IsoMemo/iso-app/assets/16759098/7fd0ec1b-3e6a-492b-8252-bc6b6f76d777)
