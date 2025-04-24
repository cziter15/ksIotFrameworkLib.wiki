# Application rotator

Application rotator is an object that spawns applications in a carousel-like manner.

When one application is unable to start or requested termination (by returning false from one of it's init methods, or loop method), then the rotator will release application's resources and instantiate next defined application.