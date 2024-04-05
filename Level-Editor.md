# Level Class
## Constructor
Initializes 

## isFaceBorder
Checks if the inputted values are on the edge of the face

## facesOfCoordinate
Determines the current face of the inputted coordinates

## getTile
Gets the data from the inputted level point and checks with the factory to see if a tile already exists there

## setTileBehavior
Uses getTile to get the levelPoint's data, then changes the behavior to the inputted behavior

## adjacentLevelPoint
Checks what 

## activateBehavior
Gets the behavior context of the slide using the behaviorContextFactory, then activates the "slide on" behavior of the current tile. After the behavior is activated, if the entity has not stopped sliding, then the "slide into" behavior of the next tile is activated.

## calculateSlide
Sets the slide direction and activates the starting context of the slide using the direction. While the slide continues, the entity's current face is compared with the next tile's face. If the face is different, then the slide direction is changed using the FaceToDirectionMap using the upcoming face. Then the entity's position is set to the nextPosition, and nextPosition is set to null.

### LevelPoint

### LevelPointFactory

### behaviorContextFactory
# 