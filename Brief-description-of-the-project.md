This is an API, and its code has several layers, represented as packages inside the project:

## api package
The first package contains the ChallengeAPI class. This class has a method for each API endpoint, as well as brief documentation about them. This was made thanks to Swagger.

## controller package
A controller for the API under the name ChallengeController.
This class handles all errors and possible Java exceptions, and serves as bridge between the API and BO classes.

## bo package
The bo package contains the class ChallengeBO, in charge of all database operations. This class communicates with the controller.

## model package
This package contains the model classes, representing the objects shown in the Swagger: PackageAssignments and PackageData.
### PackageAssignments 
Represents an assignment idPackage -> idVehicle, this is, in which vehicle is the package.
idRow -> internal row numeration
idPackage -> the id of the package
idVehicle -> the id of the vehicle that contains the package

### PackageData 
Represents the location of a package in a certain moment.
idRow -> internal row numeration
idPackage -> the id of the package
idVehicle -> the id of the vehicle that contains the package
location -> the name of the town in which the vehicle with the package is
latitude -> latitude coordinate, necessary for GPS tracking
longitude -> longitude coordinate, necessary for GPS tracking
timestamp -> the exact moment of time when the petition has been asked

## other packages
### database package
This package contains the communication with the database tables: PackageAssignmentsRepository and PackageDataRepository.
These interfaces are needed by the JPA.

### utils package
Package with database configuration (AppConfig) and an error class (ErrorReturn) to write custom errors for the API responses.
