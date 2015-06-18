# Changes
## viewFactorsGen
viewFactorsGen was modified to ease the development of alternative methods for visibility testing.

So far, 3 special options are provided to exchange additional geometry and visibility data:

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
                             (Not applicable for parrun.)

A simple binary file format is used to achieve efficient input and output (for now cf. [VisibilityIO.C](https://github.com/twt-gmbh/OpenFOAM-dev/blob/master/applications/utilities/preProcessing/viewFactorsGen/VisibilityIO.C)).

Further modifications are possible for alternative view factor calculations or even solvers.