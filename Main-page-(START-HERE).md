



## Landscape Control Point Wrapper object
### Function: GetRelativeLocation

#### Description:
Returns the location of the spline point in Landscape-space.

#### Return Type:
FVector - The relative location of the spline point.

### Function: GetRelativeRotation

#### Description:
Returns the rotation of the tangent vector at the spline point in Landscape-space.

#### Return Type:
FRotator - The relative rotation of the tangent vector.

### Function: GetWorldLocation

#### Description:
Returns the location of the spline point in world space.

#### Return Type:
FVector - The world location of the spline point.

### Function: GetWidth

#### Description:
Returns the half-width of the spline at the point.

#### Return Type:
float - The half-width of the spline.

### Function: GetLayerWidthRatio

#### Description:
Returns the layer width ratio of the spline at the point.

#### Return Type:
float - The layer width ratio of the spline.

### Function: GetSideFalloff

#### Description:
Returns the falloff at the sides of the spline at the point.

#### Return Type:
float - The side falloff of the spline.

### Function: GetLeftSideFalloffFactor

#### Description:
Returns the falloff factor on the left side of the spline at the point.

#### Return Type:
float - The left side falloff factor of the spline.

### Function: GetRightSideFalloffFactor

#### Description:
Returns the falloff factor on the right side of the spline at the point.

#### Return Type:
float - The right side falloff factor of the spline.

### Function: GetLeftSideLayerFalloffFactor

#### Description:
Returns the layer falloff factor on the left side of the spline at the point.

#### Return Type:
float - The left side layer falloff factor of the spline.

### Function: GetRightSideLayerFalloffFactor

#### Description:
Returns the layer falloff factor on the right side of the spline at the point.

#### Return Type:
float - The right side layer falloff factor of the spline.

### Function: GetEndFalloff

#### Description:
Returns the falloff at the start/end of the spline (if this point is a start or end point, otherwise ignored).

#### Return Type:
float - The end falloff of the spline.