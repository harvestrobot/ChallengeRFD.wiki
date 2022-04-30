This API has 4 endpoints:

## getPackageData
Description: gets the tracking information for a given package

1. Type: GET
2. Parameters: 
- idPackage -> the id of the package you want to know its tracking
3. Output: the tracking information of the idPackage
4. Accesible by: /tracking

## postPackageData
Description: updates the tracking information of a given package

Type: POST

Parameters (in body):
- idPackage -> the id of the package to save the tracking
- idVehicle -> the id of the vehicle that carries the package
- location -> the city where the package is
- latitude -> the latitude point of the location's package
- longitude -> the longitude point of the location's package

Output: the same data as the input

Accesible by: /tracking

## postPackage
Description: assigns a package to a car

Type: POST

Parameters (in body):
- idPackage -> the id of the package that wants to be registered
- idVehicle -> the id of the vehicle that carries the package

Output: the same data as the input

Accesible by: /package

## deletePackage
Description: deletes the assignment package->car

Type: DELETE

Parameters: 
- idPackage -> the id of the package you want to delete

Output: the assignment(s) deleted

Accesible by: /package