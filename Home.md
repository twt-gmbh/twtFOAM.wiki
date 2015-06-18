# Changes
* **viewFactorsGen**

    Special options for the operating mode:

        -mode raytracing     Use raytracing to estimate the visibility of coarse
                             faces and generate F. (This is the default.)
        -mode writeScene     Write the geometry to be used for visibility testing
                             and quit. Generates two .obj files:
                             - visibilityTestSurface.obj contains the detailed
                               surface and coarse face labels
                             - visibilityTestPoints.obj contains the coarse
                               face centres and surface normals
                             (Not applicable for parrun.)
        -mode readVisibility Read visibility from binary file "visibility"
                             and generate F.
                             (Not applicable for parrun.)`