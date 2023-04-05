Holds the data and methods relevant to a single open3D triangle mesh.

The following is a list of public methods / properties available.

## Init / creation:

Requires open3D triangle mesh or string path to a ply file to import as a mesh. If importing from a path, will clean the mesh first.

Has optional options for enabling debug mode (printing more step by step), and linear calibration overrides.

## Visualization:

#### VisualizeMesh()
Takes: Nothing!

Pauses execution and shows a 3d window of the triangle mesh of the Mesh Container. Execution resumes once window is closed.

#### VisualizeNewCoordinatesWithMesh()
Takes: coords: np.ndarray

Given a set of coordinates, renders the Mesh Containers triangleMesh + the coordinates as well.

#### VisualizeSelectedPoints()
Takes: selectedPointIndexesSets: list\['PickedPointSet'\]

Similar to above, except instead of visualizing a single array of 3D coordinates, you can visualize (on top of the MeshContainers triangleMesh) a list of PickedPointSets (either by object reference or string name). Each set will be a different random color

## PickedPointSets:

#### GetPickedPoints()
Takes: pickedPointSetName: str, numPoints: int, Optional ShouldForceNew : bool = False

prompts the user to create a PickedPointSet of given name, containing number of points, overwriting the previous PickedPointSet of the same name if it already exists within the object itself (only is ShouldForceNew be True). The PickedPointSet is stored within the object in the Mesh Containers dictionary property by the name of "PickedPointSet**s**" using the pickedPointSetName as the key, and it is also returned by the method call itself.

#### SetPickedPoints()
Takes: pickedPointSetName: str, pointIndexes: np.ndarray

Instead of the user being prompted, a numpy array of point Indexes can be inputted directly into this function to create a pickedPointSet that will be stored in the Mesh Containers, using the key name provided. _Useful for automation of tasks with predefined points!_

## Measurement:

#### FindDepth()
Takes: Optional planePointsName: str = None, Optional depthPointName: str = None

First prompts the user to select 3 points to act as a bottom plane, then asks to user to pick a single point. the height from this point to the plane is calculated, allowing for finding the depth (or height) of 3D features. This is done with the generation of temporary PickedPointSets, but by defining the optional variables, you can input your own PickedPointSets instead of prompting the user for automation purposes.

#### GetDistanceBetweenPoints()
Takes: Optional numberOfPoints : int = 2, Optional pickedPointSetPerimeterName: str = None, Optional close : bool = False

Finds the distances between points. By default it is 2 points but you can increase it to more, and the distances from each point to the next will be summed and returned. Enabling "close" also adds the distance the last point to the first point, effectively creating a means to measure perimeter. As with above, a PickedPointSet can be defined for automation purposes.

## Segmentation:

#### CropByBoundingBox()
Takes: Optional boundingBoxInitialPPSName : str = None, Optional cubeHalfOffsetHeight : float = 0.1, Optional previewCrop : bool = False

User selects 4 points, and the region inside that section is cropped out and returned as another MeshContainer. The PickedPointSet can instead be predefined for automation purposes. Note that this current implementation is currently imperfect since it "rounds" the 4 points into a rectangle.

#### DivideByColorBandFilter()
Takes: bottomBound : float, topBound : float, isbandPass : bool, colorChannel : str or int

Color Channel BandPass/Reject filter. Color Channel can be defined as a color string (red green blue hue saturation value) or an int from 0-5 that references the string's order. Top/Bottom bounds are for establishing the boundries of the band, given the color values exist in a range between 0 and 1.0. What is returned are 2 values, the passed MeshContainer and the reject MeshContainer.

#### DivideGiven2PPS()
Takes: Optional PPSInsideName: str = "<span dir="">\_</span>InsidePoints", Optional PPSOutsideName: Optional str = "<span dir="">\_</span>OutsidePoints", Optional numNewPoints: int = 4, Optional weights : np.ndarray = np.asarray(\[1,1,1,1\])

Given an inner and outer picked point set (if name not found, user will be prompted), find the color channel most likely to divide them by the Otsu method. Optional weights an be set to increase the importance of certain properties when comparing color channels

#### DivideByOtsuColor()
Takes: colorChannel : str or int, Optional valToPass : float = 1.0

Divide the mesh via the Otsu method on a given color channel. The side that contains the valToPass will be the passed meshContainer, while the other will eb the reject.

#### DivideByOtsuColorSinglePickedPoint()
Takes: colorChannel : str or int, Optional singlePickedPointSetName : str = "<span dir="">\_</span>SinglePoint"

Just like the function above, but this time the valToPass comes from a user picked / defined pickedPoint.

#### RemoveCompletelyBlackPoints()
Takes: Optional maxBrightness : float = 0.01

Removes all points in the mesh that are darker than the maxBrightness value. Used to get rid of black vertex artifacting