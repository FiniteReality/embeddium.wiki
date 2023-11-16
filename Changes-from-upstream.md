* Apply packed normals, lights & colors from baked quad vertex data
* Read Forge `ModelData` map from the world when creating chunk meshing tasks 
* Call Forge overloads of various `BakedModel` and `BlockState` methods (e.g. `IForgeBlockState#getLightEmission`, `IForgeBakedModel#getRenderLayers`, `IForgeBakedModel#getQuads`)
* Modify `BlockOcclusionCache` to call appropriate Forge APIs, and also remove upstream's cullface change
* Support entities with infinite bounding boxes properly
* Frustum cull block entities
* Add `WorldSliceLocal` as a wrapper around `WorldSlice`, to mimic vanilla passing a unique object for each subchunk, without impacting allocation rate significantly
* Apply flat lighting to `BakedQuad`s with AO disabled
* Disable quad reorienting for a given direction if at least one quad disables AO (avoids Z-fighting)
* Introduce naive translucency sorting (will be superseded by GFNI)
* Introduce full-precision vertex format (https://github.com/CaffeineMC/sodium-fabric/pull/2116)
* Support custom `ColorResolver` usage when retrieving block colors (https://github.com/CaffeineMC/sodium-fabric/issues/2166)
* Support directing block rendering to an alternative render pipeline (e.g. CodeChickenLib, or Forge lighting)
* Call `WorldRenderer.getLightmapCoordinates` on blocks if they are not emissive, rather than always using Sodium's override (allows dynamic lights mods to work without mixing into Sodium code)