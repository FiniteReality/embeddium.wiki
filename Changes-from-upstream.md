* Support custom `ColorResolver` usage when retrieving block colors (https://github.com/CaffeineMC/sodium-fabric/issues/2166)
* Support directing block rendering to an alternative render pipeline (e.g. CodeChickenLib, or Forge lighting)
* Introduce full-precision vertex format (https://github.com/CaffeineMC/sodium-fabric/pull/2116)
* Apply packed normals, lights & colors from baked quad vertex data
* Read Forge `ModelData` map from the world when creating chunk meshing tasks 
* Call Forge overloads of various `BakedModel` and `BlockState` methods (e.g. `IForgeBlockState#getLightEmission`, `IForgeBakedModel#getRenderLayers`, `IForgeBakedModel#getQuads`)
* Modify `BlockOcclusionCache` to call appropriate Forge APIs, and also remove upstream's cullface change