This API has 4 endpoints:

## getPackageData
1. **Description**: gets the tracking information for a given package
2. **Type**: GET
3. **Parameters**: 
- idPackage -> the id of the package you want to know its tracking
4. **Output**: the tracking information of the idPackage
5. **Accessible by**: /tracking

## postPackageData
1. **Description**: updates the tracking information of a given package
2. **Type**: POST
3. **Parameters **(in body):
- idPackage -> the id of the package to save the tracking
- idVehicle -> the id of the vehicle that carries the package
- location -> the city where the package is
- latitude -> the latitude point of the location's package
- longitude -> the longitude point of the location's package
4. **Output**: the same data as the input
5. **Accessible by**: /tracking

## postPackage
1. **Description**: assigns a package to a car
2. **Type**: POST
3. **Parameters **(in body):
- idPackage -> the id of the package that wants to be registered
- idVehicle -> the id of the vehicle that carries the package
4. **Output**: the same data as the input
5. **Accessible by**: /package

## deletePackage
1. **Description**: deletes the assignment package->car
2. **Type**: DELETE
3. **Parameters**: 
- idPackage -> the id of the package you want to delete
4. **Output**: the assignment(s) deleted
5. **Accessible by**: /package