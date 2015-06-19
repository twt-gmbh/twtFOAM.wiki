# Changes
## viewFactorsGen
viewFactorsGen was modified to ease the development of alternative methods for visibility testing.

### Command line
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

### File format
A simple binary file format is used to achieve efficient input and output of visibility information.
It depends on the arch type and for now is as follows:

(file header:)

	magic                char[16]
	version              float
	# of test points     uint

(for each test point:)

	test point id        uint
	test point coords    float[3]
	# of visible labels  uint
	visible labels       uint[# of visible labels]

(file tail: copy of the file header)

### Development
Further modifications are possible for alternative view factor calculations or even solvers.