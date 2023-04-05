Objects stored within MeshContainers. Holds named sets of PickedPoints and properties to extract information about them. ONLY APPLIES TO THE MESH THE PICKED POINTS CAME FROM. Cropping or any function that changes vertex count on the parent mesh will make the current set invalid, which is why those operations result in new MeshContainers rather than modifying itself.


## Functions

#### GetColorChannelByInt

Takes int or str.

returns a 1D numpy array of a specific color channel of all points in the picked points set

#### GetColorStatsByInt

Takes int or str.

returns a 1D numpy array of quartiles 1, 2 and 3 of a specific color channel of all points in the picked points set

## Properties

#### indexes

1D numpy array of the vertex indices that make up the set. 

#### coordinates

2D numpy array of the vertex X Y Z positions in order of the indexes

#### coordinates_Quartiles

Returns a list of quartile 1, 2, 3 for each XYZ dimension

#### RGB

2D numpy array of the vertex R G  B colors in order of the indexes

#### RGB_Quartiles

Returns a list of quartile 1, 2, 3 for each RGB channel

#### HSV

2D numpy array of the vertex H S V colors in order of the indexes

#### HSV_Quartiles

Returns a list of quartile 1, 2, 3 for each HSV channel

#### pointCount

Number of points in the set