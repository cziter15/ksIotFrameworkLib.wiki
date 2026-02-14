# Device Portal

The **Device Portal** is a built-in web interface for device configuration, monitoring, and management.

---

## 📖 Overview

The Device Portal (`ksDevicePortal`) provides a **local network-accessible web interface** that allows you to:
- Configure WiFi and MQTT settings
- Upload OTA firmware updates
- Monitor device status in real-time
- Access an interactive web terminal
- Browse the device file system

No cloud or internet connection required — everything works over your local network.

---

## 🌐 Accessing the Portal

### Find Your Device

**Method 1: Serial Monitor**
```
[ksDevicePortal] Portal available at: http://192.168.1.100
```

**Method 2: mDNS**
```
# Browser URL
http://MyDevice.local

# Or find via mDNS browser
avahi-browse _http._tcp
```

**Method 3: Network Scan**
```bash
nmap -p 80 192.168.1.0/24
```

### Open in Browser

```
http://[device-ip]
```

No authentication required (local network only).

---

## 🎨 Portal Interface

### Main Dashboard

```
┌────────────────────────────────────────┐
│  MyDevice - Device Portal            │
├────────────────────────────────────────┤
│  Status: Online                     │
│  WiFi: Connected (-45 dBm)         │
│  MQTT: Connected                  │
│  Uptime: 2 days 14 hours          │
│  Free Heap: 180KB                 │
├────────────────────────────────────────┤
│  [Configuration] [Firmware] [Terminal]│
└────────────────────────────────────────┘
```

---

## ⚙️ Configuration Pages

### WiFi Configuration

```
WiFi Settings
├─────────────────────────────────┐
│ SSID: [MyNetwork           ] │
│ Password: [*********       ] │
│ Static IP: ( )             │
│    IP: [192.168.1.50    ] │
│    Gateway: [192.168.1.1] │
│                            │
│ [Save] [Test Connection]   │
└─────────────────────────────┘
```

**Features:**
- Network scanning (shows available SSIDs)
- Connection testing
- Static IP configuration
- Saved to `ksWifiConfigProvider`

### MQTT Configuration

```
MQTT Settings
├─────────────────────────────────┐
│ Broker: [192.168.1.100     ] │
│ Port:   [1883              ] │
│ Username: [                ] │
│ Password: [*********       ] │
│ Client ID: [MyDevice       ] │
│                            │
│ [Save] [Test Connection]   │
└─────────────────────────────┘
```

**Features:**
- Connection testing
- Client ID configuration
- Saved to `ksMqttConfigProvider`
- Auto-reconnect on save

---

## ⬆️ OTA Firmware Updates

### Firmware Update Page

```
Firmware Update
├─────────────────────────────────┐
│ Current: v1.0.2                │
│                                │
│ [Choose File] .bin firmware     │
│                                │
│ Progress: [==========] 65%      │
│                                │
│ [Upload] [Reboot]              │
└─────────────────────────────────┘
```

### Update Process

1. **Prepare Firmware:**
   ```bash
   pio run
   # Find .bin in .pio/build/esp32dev/
   ```

2. **Upload via Portal:**
   - Click "Choose File"
   - Select `.bin` file
   - Click "Upload"
   - Wait for progress to complete

3. **Automatic Reboot:**
   - Device reboots automatically
   - New firmware active

### Benefits

- No physical access required
- Update from anywhere on local network
- Safe upload with progress indicator
- Auto-rollback on failure

---

## 💻 Web Terminal

### Terminal Interface

```
Terminal
┌─────────────────────────────────┐
│ [Ready]                       │
│ > log_level debug             │
│ [Log level set to: DEBUG]    │
│ > wifi_status                │
│ [WiFi: Connected]              │
│ [SSID: MyNetwork]             │
│ [IP: 192.168.1.100]          │
│ [RSSI: -45 dBm]              │
│ > help                       │
│ [Available commands:]         │
│ [  help, log_level,          │
│ [  wifi_status, mqtt_status,  │
│ [  restart, factory_reset]   │
└─────────────────────────────────┘
```

### Built-in Commands

| Command | Description |
|---------|-------------|
| `help` | List all commands |
| `log_level [level]` | Set log level (info, debug, error) |
| `wifi_status` | Show WiFi connection info |
| `mqtt_status` | Show MQTT connection info |
| `restart` | Restart device |
| `factory_reset` | Clear all config and reboot |
| `heap` | Show free heap memory |
| `uptime` | Show device uptime |

### Custom Commands

Add your own terminal commands:

```cpp
class MyComponent : public ksComponent
{
protected:
    bool postInit() override {
        // Register terminal command
        auto portal = findComponent<ksDevicePortal>();
        if (portal) {
            portal->addCommand("read_sensor", [this](auto args) {
                float value = readSensor();
                portal->terminalPrint("Sensor: " + String(value));
            });
        }
        return true;
    }
};
```

---

## 📊 Status Monitoring

### Real-time Status

The portal displays live device information:

```
Device Status
┌────────────────────────────────────┐
│ Uptime:     2 days, 14:32:05      │
│ WiFi:       Connected (192.168.1.100)│
│ Signal:     -45 dBm                │
│ MQTT:       Connected               │
│ Broker:     192.168.1.100:1883     │
│ Free Heap:  180234 bytes           │
│ CPU Speed:  240 MHz               │
└────────────────────────────────────┘
```

### Auto-Refresh

Status updates automatically every 5 seconds.

---

## 📁 File System Browser

Browse and manage device files:

```
File System
┌────────────────────────────────────┐
│ / (root)                         │
│ ├─ config.json   (2.3 KB)        │
│ ├─ firmware.bin   (512 KB)        │
│ └─ log.txt       (15 KB)          │
│                                    │
│ [Upload] [Delete] [Download]      │
└────────────────────────────────────┘
```

---

## 💡 Using the Portal

### First-Time Setup

1. **Boot Device:**
   - Device creates AP: `MyDevice_Config`
   
2. **Connect to AP:**
   - WiFi: `MyDevice_Config`
   - Password: `configure123`
   
3. **Open Portal:**
   - Browser redirects to portal
   - Or: `http://192.168.1.4`
   
4. **Configure WiFi:**
   - Enter network credentials
   - Click Save
   
5. **Configure MQTT:**
   - Enter broker details
   - Click Save
   
6. **Device Reboots:**
   - Connects to your network
   - Access at new IP

### Reconfiguration

1. **Access Portal:**
   ```
   http://device-ip
   ```

2. **Navigate to Settings:**
   - WiFi or MQTT page
   
3. **Update Settings:**
   - Change values
   - Click Save
   
4. **Auto-Reconnect:**
   - Device reconnects with new settings

---

## 🛠️ Advanced Features

### JSON Configuration API

Direct configuration via REST API:

```bash
# Get configuration
curl http://device-ip/api/config

# Set WiFi
curl -X POST http://device-ip/api/config/wifi \
  -H "Content-Type: application/json" \
  -d '{"ssid":"MyNetwork","password":"pass"}'

# Set MQTT
curl -X POST http://device-ip/api/config/mqtt \
  -H "Content-Type: application/json" \
  -d '{"broker":"192.168.1.100","port":1883}'
```

### WebSocket Terminal

Programmatic terminal access:

```javascript
const ws = new WebSocket('ws://device-ip/terminal');

ws.onmessage = (event) => {
    console.log('Output:', event.data);
};

ws.send('wifi_status');
```

---

## 🔒 Security Considerations

### Local Network Only

- **No HTTPS** — HTTP only (local network)
- **No Authentication** — Trust local network
- **No Encryption** — Plain text

### Production Deployment

For production, consider:
- **Network isolation** — Separate IoT VLAN
- **Firewall rules** — Block from internet
- **VPN access** — Remote access via VPN

### Disable in Production

```cpp
bool init() override {
    #ifdef PRODUCTION
        // Don't add portal in production
        return true;
    #endif
    
    addComponent<ksDevicePortal>();
    return true;
}
```

---

## 📖 Portal Examples

### Example 1: Basic Usage

```cpp
class MyApp : public ksApplication
{
protected:
    bool init() override {
        // Add WiFi connector
        addComponent<ksWifiConnector>("MyDevice");
        
        // Add MQTT connector
        addComponent<ksMqttConnector>();
        
        // Add device portal
        addComponent<ksDevicePortal>();
        
        return true;
    }
};
```

### Example 2: With Custom Commands

```cpp
class AdvancedApp : public ksApplication
{
protected:
    bool postInit() override {
        auto portal = findComponent<ksDevicePortal>();
        if (!portal) return true;
        
        // Add restart command
        portal->addCommand("reset", [](auto args) {
            ESP.restart();
        });
        
        // Add sensor read command
        portal->addCommand("sensor", [](auto args) {
            float value = readDHTSensor();
            portal->terminalPrint("Temperature: " + String(value));
        });
        
        return true;
    }
};
```

---

## 📖 Related Topics

- **[Components-Reference](Components-Reference)** — ksDevicePortal component
- **[Configuration](Configuration)** — Configuring via portal
- **[Advanced-Topics](Advanced-Topics)** — WebSocket terminal API
