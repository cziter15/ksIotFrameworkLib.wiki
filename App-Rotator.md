# App Rotator

The **App Rotator** provides automatic failover and multi-application support, allowing your device to seamlessly switch between different operational modes.

---

## 📖 Overview

The App Rotator (`ksAppRotator`) acts as a **carousel manager** for your applications. It attempts to run applications in sequence, automatically switching to the next one if the current application fails or requests termination.

### Key Benefits

- **Automatic Failover** — Switch to config app on errors
- **Multi-Mode Operation** — Main app + config assistant
- **Resilience** — Device never gets stuck in broken state
- **Easy Setup** — First boot provisioning flow

---

## 🎯 How It Works

```
┌─────────────────────────────────────────────────────────┐
│              Application Rotator Loop                 │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
           ┌─────────────────────┐
           │ Try Application #1 │
           └────┬──────────┬───┘
                │          │
          Success │          │ Failed
                │          ▼
                │   ┌─────────────┐
                │   │ Try App #2   │
                │   └─────┬──────┘
                │         │
                │   Success│
                │         │
                ▼         ▼
           ┌─────────────────────────┐
           │ Run App Loop Forever   │
           │ Until app returns false│
           └─────────────────────────┘
```

---

## 📝 Implementing App Rotator

### Using the Macro

The framework provides a convenient macro to implement the rotator:

```cpp
#include <ksf/ksAppRotator.h>
#include "MyMainApp.h"
#include "MyConfigApp.h"

// In main.cpp
KSF_IMPLEMENT_APP_ROTATOR(
    MyMainApp,      // First application
    MyConfigApp     // Fallback application
)
```

### What the Macro Does

1. Implements Arduino's `setup()` function
2. Implements Arduino's `loop()` function
3. Creates application instances
4. Manages rotation between applications
5. Handles cleanup and error recovery

---

## 🎨 Common Patterns

### Pattern 1: Main App + Config App

The most common use case:

```cpp
class MainApp : public ksApplication
{
protected:
    bool init() override {
        // Check if configured
        if (!hasWiFiCredentials()) {
            return false;  // Go to config app
        }
        
        // Normal operation
        addComponent<ksWifiConnector>("MyDevice");
        addComponent<ksMqttConnector>();
        addComponent<DeviceLogic>();
        return true;
    }
};

class ConfigApp : public ksApplication
{
protected:
    bool init() override {
        // Setup mode components
        addComponent<ksWifiConfigurator>();
        addComponent<ksDevicePortal>();
        addComponent<ksLed>(LED_BUILTIN);
        return true;
    }
    
    bool loop() override {
        // Auto-restart when configured
        if (isWiFiConfigured()) {
            return false;  // Back to main app
        }
        return true;
    }
};
```

### Pattern 2: Multiple Fallbacks

You can have multiple fallback applications:

```cpp
KSF_IMPLEMENT_APP_ROTATOR(
    MainApp,        // Try main first
    DiagnosticApp,  // Falls back to diagnostics
    ConfigApp       // Last resort: full setup
)
```

### Pattern 3: Error Recovery

Main app can detect errors and trigger config mode:

```cpp
class MainApp : public ksApplication
{
private:
    int connectionFailures = 0;
    
protected:
    bool loop() override {
        auto wifi = findComponent<ksWifiConnector>();
        
        if (!wifi->isConnected()) {
            connectionFailures++;
            
            // Too many failures, go to config
            if (connectionFailures > 10) {
                return false;  // Trigger rotator
            }
        } else {
            connectionFailures = 0;  // Reset on success
        }
        
        return true;
    }
};
```

---

## 🔄 Rotation Conditions

Applications are rotated when any of these occur:

### 1. init() Returns False

```cpp
bool init() override {
    if (missingConfig) {
        return false;  // Rotate immediately
    }
    return true;
}
```

### 2. postInit() Returns False

```cpp
bool postInit() override {
    auto mqtt = findComponent<ksMqttConnector>();
    if (!mqtt) {
        return false;  // Required component missing
    }
    return true;
}
```

### 3. loop() Returns False

```cpp
bool loop() override {
    if (fatalError) {
        return false;  // Stop and rotate
    }
    return true;
}
```

### 4. Constructor Throws Exception

```cpp
class MyApp : public ksApplication
{
    MyComponent* comp;
    
    MyApp() {
        // If this throws, rotator catches it
        comp = new MyComponent();
    }
};
```

---

## 💡 Best Practices

### 1. Validate Prerequisites in init()

```cpp
bool init() override {
    // Check configuration exists
    if (!configExists()) {
        return false;  // Let config app handle it
    }
    
    // Validate required hardware
    if (!sensorPresent()) {
        return false;  // Go to diagnostics
    }
    
    // All good, add components
    addComponent<ksWifiConnector>();
    return true;
}
```

### 2. Use Config App for Setup

```cpp
class ConfigApp : public ksApplication
{
protected:
    bool init() override {
        // WiFi configurator creates AP
        addComponent<ksWifiConfigurator>();
        
        // Device portal for web setup
        addComponent<ksDevicePortal>();
        
        // LED indicates setup mode
        addComponent<ksLed>(LED_BUILTIN);
        
        return true;
    }
    
    bool loop() override {
        auto led = findComponent<ksLed>();
        
        // Blink fast in config mode
        led->pattern(0b10101010);
        
        // Check if setup complete
        if (hasWiFiCredentials() && hasMqttSettings()) {
            saveConfiguration();
            return false;  // Exit config mode
        }
        
        return true;
    }
};
```

### 3. Clear State Transitions

```cpp
class MainApp : public ksApplication
{
protected:
    bool postInit() override {
        // Get references
        auto led = findComponent<ksLed>();
        led->pattern(0b11001100);  // Slow blink = active
        return true;
    }
};

class ConfigApp : public ksApplication
{
protected:
    bool postInit() override {
        auto led = findComponent<ksLed>();
        led->pattern(0b10101010);  // Fast blink = config
        return true;
    }
};
```

### 4. Graceful Degradation

```cpp
class MainApp : public ksApplication
{
private:
    bool degradedMode = false;
    
protected:
    bool loop() override {
        auto wifi = findComponent<ksWifiConnector>();
        
        if (!wifi->isConnected()) {
            if (!degradedMode) {
                enterDegradedMode();
                degradedMode = true;
            }
            
            // Check for too long offline
            if (offlineTime() > 3600000) {  // 1 hour
                return false;  // Go to config app
            }
        } else {
            degradedMode = false;
        }
        
        return true;
    }
};
```

---

## 🎨 Complete Example

### Two-Application System

```cpp
// MainApp.h
#pragma once
#include <ksf/ksApplication.h>
#include <ksf/comp/ksWifiConnector.h>
#include <ksf/comp/ksMqttConnector.h>
#include <ksf/comp/ksLed.h>

class MainApp : public ksApplication
{
protected:
    bool init() override {
        // No configuration? Go to setup
        if (!hasWiFiConfig() || !hasMqttConfig()) {
            return false;
        }
        
        // Add main application components
        addComponent<ksWifiConnector>("IoTDevice");
        addComponent<ksMqttConnector>();
        addComponent<ksLed>(LED_BUILTIN);
        
        return true;
    }
    
    bool postInit() override {
        auto led = findComponent<ksLed>();
        if (led) {
            led->pattern(0b11001100);  // Running indicator
        }
        return true;
    }
};

// ConfigApp.h
#pragma once
#include <ksf/ksApplication.h>
#include <ksf/comp/ksWifiConfigurator.h>
#include <ksf/comp/ksDevicePortal.h>
#include <ksf/comp/ksLed.h>

class ConfigApp : public ksApplication
{
protected:
    bool init() override {
        // Setup mode components
        addComponent<ksWifiConfigurator>();
        addComponent<ksDevicePortal>();
        addComponent<ksLed>(LED_BUILTIN);
        return true;
    }
    
    bool postInit() override {
        auto led = findComponent<ksLed>();
        if (led) {
            led->pattern(0b10101010);  // Config mode indicator
        }
        return true;
    }
    
    bool loop() override {
        // Auto-exit when configured
        if (hasWiFiConfig() && hasMqttConfig()) {
            return false;  // Go back to main app
        }
        return true;
    }
};

// main.cpp
#include <ksf/ksAppRotator.h>
#include "MainApp.h"
#include "ConfigApp.h"

using namespace ksf;

// Implement application rotation
KSF_IMPLEMENT_APP_ROTATOR(
    MainApp,    // Main application
    ConfigApp   // Configuration application
)
```

---

## 🔧 Advanced Usage

### Custom Rotation Logic

For complex scenarios, implement custom logic:

```cpp
class SmartRotator : public ksAppRotator
{
protected:
    bool shouldRestartApp() override {
        // Custom logic to decide if app should restart
        auto lastErrorTime = getLastApplicationErrorTime();
        auto timeSinceError = millis() - lastErrorTime;
        
        // Wait 5 minutes before retrying failed app
        if (timeSinceError < 300000) {
            return false;  // Skip to next app
        }
        
        return true;
    }
};
```

### Application State Persistence

Persist state between applications:

```cpp
class ConfigApp : public ksApplication
{
protected:
    bool loop() override {
        if (configurationComplete()) {
            // Save completion flag
            saveFlag("config_complete", true);
            return false;
        }
        return true;
    }
};

class MainApp : public ksApplication
{
protected:
    bool init() override {
        if (!loadFlag("config_complete")) {
            return false;  // Go to config
        }
        
        // Clear flag for next time
        saveFlag("config_complete", false);
        
        addComponent<ksWifiConnector>();
        return true;
    }
};
```

---

## 📊 Behavior Characteristics

### Restart Order

```
Boot → App 1 → (fails) → App 2 → (fails) → App 3 → (succeeds) → Run
                                      ↑
                                 App 3 fails
                                      ↓
Boot → App 1 → (succeeds) → Run
```

### Application Lifecycle

Each rotation:
1. Destroys previous application completely
2. Creates new application instance
3. Calls init() → postInit() → loop()
4. Runs until failure or manual termination

### Memory Management

- Old application fully destroyed before new one created
- All components and resources released
- Fresh start on each rotation

---

## ⚠️ Common Mistakes

### Don't: Infinite Rotation

```cpp
bool loop() override {
    if (somethingMinor) {
        return false;  // ❌ Too sensitive, causes loop
    }
    return true;
}
```

### Don't: Forget Reset Logic

```cpp
bool init() override {
    if (needConfig) {
        return false;
    }
    
    // ❌ Forgets to check again next time
    addComponent<ksWifiConnector>();
    return true;
}
```

### Don't: Assume Global State

```cpp
int globalCounter = 0;  // ❌ Survives rotation

class MyApp : public ksApplication {
    bool loop() override {
        globalCounter++;  // Wrong! App may rotate
        return true;
    }
};
```

---

## 📖 Related Topics

- **[Application](Application)** — Applications being rotated
- **[Component](Component)** — Components within applications
- **[Getting-Started](Getting-Started)** — First-time setup guide
- **[Examples](Examples)** — Complete working examples
