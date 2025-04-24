Application rotator is an object that spawns applications in a carousel-like manner.

When one application is unable to start or requested termination (by returning false from one of it's init methods, or loop method), then the rotator will release application's resources and instantiate next defined application.

## Important

App Rotator also implements `setup()` and `loop()` Arduino methods. This is where application logic is executed.

## Usage

The rotator can be instantiated using `KSF_IMPLEMENT_APP_ROTATOR` macro, as follows:

```cpp

#include "apps/zgateway/ZigbeeGateway.h"
#include "apps/config/ZigbeeGatewayConfig.h"

using namespace apps;

/*!
	Main function of the Zigbee Gateway application. This function initializes the application and starts the main loop.
*/
KSF_IMPLEMENT_APP_ROTATOR
(
	/*!
		ZigbeeGateway application class. This class handles all the logic of the Zigbee Gateway application.
		The application connects to a Zigbee network, receives messages, and processes them according to the configuration.
	*/
	zgateway::ZigbeeGateway,

	/*!
		ZigbeeGateway configuration class.
		This class holds all the configuration data for the Zigbee Gateway application.
		The configuration is loaded from a JSON file or can be set manually.

	*/
	config::ZigbeeGatewayConfig
)
```

The contents above are typically the contents of your `main.cpp` file.