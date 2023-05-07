## Type
The type of shadow mapping to use.

- **None**  
No shadows.

- **Distorted**  
Applies a curve to the shadow map to increase detail near the camera. Similar to a fisheye lens for a camera.

- **Cascaded**  
Separates the shadow map into 4 cascades for increasing detail near the camera. Slower, but more ideal for high distance shadow rendering.


## Filtering
[Settings](Shadow-Filtering-Settings)


## Resolution
Resolution of the shadow map. Higher numbers mean more accurate shadows.


## Distance
How far away shadows will be rendered.


## Brightness
Light levels are multiplied by this number when the surface is in shadows.


## Color Tinting
Determines if sun/moon light is tinted when passing through translucent colored blocks.

- Disabled  
Stained glass will cast ordinary shadows.

- Enabled  
Stained glass will cast colored shadows.

- Ignored  
Stained glass will not cast any shadows.


## Distortion
The amount of distortion to apply to the shadow map. Lower values increase detail near camera but lower further away. Applies to distorted shadows only.


## Blending
Allows colored shadows to blend multiple colors. Currently broken until Sodium supports translucent-sorting.
