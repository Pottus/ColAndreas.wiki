You'll notice quite a few functions in the include that are provided just to make some things easier and to set an example. In this page I will explain what each of these example functions do and why they are included.

## Example Functions (included in the include)

* [CA_FindZ_For2DCoord](Functions#ca_findz_for2dcoord)
    * A simple raycast, from an `700.0` to `-1000.0` at the specified X and Y location. This returns a float value that represents the highest point at those coordinates.
    * This is the ColAndreas version of the entire MapAndreas plugin, all in one function and a lot more accurate. The parameters are also the same. You can literally just turn the `MA_` to `CA_` to upgrade from MA to CA.
* [CA_RayCastExplode](Functions#ca_raycastexplode)
    * It casts rays in ALL directions. It's basically `CA_GetRoomCenter` but instead of returning the center of 3 points it returns every collided point as an array.
    * This could be used for example, calculating the size of a room instead of just the center as `CA_GetRoomCenter` does.
* [CA_IsPlayerOnSurface](Functions#ca_isplayeronsurface)
    * Boolean yielding function that tests whether a player has any collision beneath them or not.
* [CA_IsVehicleOnSurface](Functions#ca_isvehicleonsurface)
    * Boolean yielding function that tests whether a vehicle has any collision beneath it or not.
* [CA_IsPlayerInWater](Functions#ca_isplayerinwater)
    * Boolean yielding function that checks for the water planes at a players location.
* [CA_IsVehicleInWater](Functions#ca_isvehicleinwater)
    * Boolean yielding function that checks for the water planes at a vehicles location.
* [CA_IsPlayerNearWater](Functions#ca_isplayernearwater)
    * Boolean yielding function that checks for the water planes around a players location.
* [CA_IsVehicleNearWater](Functions#ca_isvehiclenearwater)
    * Boolean yielding function that checks for the water planes around a vehicles location.
* [CA_IsPlayerFacingWater](Functions#ca_isplayerfacingwater)
    * Boolean yielding function that checks for the water planes directly in front of a player.
* [CA_IsVehicleFacingWater](Functions#ca_isvehiclefacingwater)
    * Boolean yielding function that checks for the water planes directly in front of a vehicle.
* [CA_GetRoomHeight](Functions#ca_getroomheight)
    * Casts two rays, one up and the other down from the specified location. If both of these are successful then the function will return the distance between the two collided points.
* [CA_GetRoomCenter](Functions#ca_getroomcenter)
    * Casts 3 rays, in 120 degree angles from the specified point. If these are all successful then the circle they form is calculated. This function returns the center X and Y as parameters and the radius of the circle as the return value.
* [CA_IsPlayerBlocked](Functions#ca_isplayerblocked)
    * Boolean yielding function that tests whether a player has any collision in front of them or not.
* [CA_IsVehicleBlocked](Functions#ca_isvehicleblocked)
    * Boolean yielding function that tests whether a vehicle has any collision in front of it or not.

# Other Useful Functions

## Math
* [CA_EulerToQuat](Functions#ca_eulertoquat)
    * Converts a Euler angle to Quaternion
* [CA_QuatToEuler](Functions#ca_quattoeuler)
    * Converts a Quaternion angle to Euler