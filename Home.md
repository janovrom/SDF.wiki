# Deferred shading using SDF for CTU course PGR2

## Overview
This work focuses on creating deferred shading which would combine rasterized objects and objects (ie. terrain) created by raymarching (specifically sphere tracing). 
Each of the deferred shading passes consists of two steps - rasterization and raymarching. All passes are computed each frame.
1. Shadow pass 
    * Generate shadow maps for point lights
    * Generate shadow maps for directional lights
2. Geometry pass - render position, depth, normals and color
    * Rasterize scene
    * Raymarch scene
3. Light pass - render to intermediate texture with blending 1-to-1
    * Render sphere for each point light - light is computed only on fragments that pass stencil and depth test for this sphere
    * Render screen-space quad for each directional light - add shadows from skybox using raymarching
4. Final pass
    * Blit intermediate texture to default framebuffer
5. Intermediate pass
    * Display shadow maps, color, normal, depth, position textures from geometry pass and show noise texture

## Implementation details
### Noise
Noise is either precomputed, or computed on the fly in fragment shader. Noise is computed when shaders are recompiled.
Precomputing noise is done in OpenGL compute shader and speeds up the rendering by 10ms, though it has visual artifacts.

Noise on the fly        |  Noise texture
:-------------------------:|:-------------------------:
![2018-01-17__3_](/uploads/f4791646c31087e3807bb40a1989bb45/2018-01-17__3_.png) | ![2018-01-17__2_](/uploads/bb83fecd1c4da3e44c7199e104f4cfaa/2018-01-17__2_.png)

### Sphere tracing - http://erleuchtet.org/~cupe/permanent/enhanced_sphere_tracing.pdf (listings 2)
Sphere tracing is method of raymarching, when we take into account distance to closest object and move by this distance, since if it is closest, you can move without hitting anything else. Though this technique doesn't handle well rays that moves along the surface and leaves visible artifacts - it moves slightly above the ground in small steps and until it runs out of available iterations steps, since we can't have infinite loops in shaders. This is solved using paper (link above) about step over-relaxation.
The stopping criterion with fixed threshold is especially prone to this artifacts. To solve this, screen-space error is introduced, though it has its own faults - the distances are not precise, which leaves visible artifacts for shadow mapping (they can be observed on slopes, when Raymarched shadow maps are enabled but shaders are not recompiled.

With screen-space error threshold         |  With fixed threshold
:-------------------------:|:-------------------------:
![2018-01-17__9_](/uploads/efdf377d8ef92d0b02f2c1fa6e9b13e2/2018-01-17__9_.png) |  ![2018-01-17__8_](/uploads/997013315cb15c8a25fd02478cc14601/2018-01-17__8_.png)

### Cloud shadows
From each position in GBuffer, ray is casted towards spherical skybox in opposite direction to directional light.
When skybox is hit, noise value is computed and if above certain threshold, shadow is casted on the ground.

![2018-01-17__7_](/uploads/30906461bd89ae5962adb36acfe4bb38/2018-01-17__7_.png)

### Raymarched objects as shadow casters
As mentioned in Sphere tracing, screen-space error threshold leaves artifacts for shadow mapping. To avoid this, when recompiled, shaders use fixed threshold to generate positions in space. When compared, the pictures below have different terrain positions because of inaccuracy in testing when object is close enough to render.

With screen-space error threshold         |  With fixed threshold - shadows
:-------------------------:|:-------------------------:
![2018-01-17__6_](/uploads/4952d3f73cf66f31b581a3ae34ce71f8/2018-01-17__6_.png) | ![2018-01-17__5_](/uploads/1bdb7bffb2c905449a9d2400205f66fc/2018-01-17__5_.png)

![2018-01-17__10_](/uploads/7ca7ff1c1c9980e7a10c0daf29ba83eb/2018-01-17__10_.png)


### Reflection and refraction
On water surface, reflection and refraction can be enabled for rays, though it can double the time required to render a frame (especially for reflected rays, since they reflect skybox, which computes clouds procedurally - 2d perlin noise. To decide, whether use reflection or refraction, Schlick approximation for Fresnel law is used.

![2018-01-17__4_](/uploads/b95c3a856c53065937557e49805b9810/2018-01-17__4_.png)

## User interface 
### Shader variables
When shader variable is changed it is required to recompile shaders (press the compile-shaders button or just press C), since they are implemented
as preprocessor macros added to shader headers.
* Use noise texture - Instead of computing noise in fragment shader, use 2d noise texture.
* Switch sin off - Instead of build in sin function, use linear interpolation in array of sine values.
* Enable refle/refra - Enable reflection and refraction for raymarched water.
* Raymarch: shadow maps - Shadow maps are computed even for raymarched objects.
* Cloud shadows - Clouds in skybox cast shadows.

### User variables
User variables are booleans, which are used to modify OpenGL pipeline.
* Show point lights - When checked, white unlit spheres are displayed in the place of point lights. Default: checked.
* Show buffers - When checked, intermediate buffers are shown. Default: checked.
* Update statistics - When checked, synchronous time queries are ran for each pass. Default: unchecked.

### Statistics
Except CPU time and ID, all are times in milliseconds. Grouping and naming is self explaining.

### Intermediate textures
1. Left column from top to bottom
 * Two textures for directional light shadow maps
 * Two textures for point light shadow cubes
2. Right column from top to bottom
 * Color
 * Position in world space
 * Normals in world space
 * Depth buffer 
3. Red-black texture noise texture

![2018-01-17__1_](/uploads/a30a70c26b4af410e8ac5c8734bc912e/2018-01-17__1_.png)

## Download
Source and binary files for x86 Windows can be downloaded:
https://github.com/janovrom/SDF/releases