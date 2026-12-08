# Wi-Fi Device Setup Guide

**Document type:** User and integrator guide  
**Status:** Based on supplied setup notes; confirm steps against the exact product and firmware revision  
**Last reviewed:** 2026-12-08

## Before you start

You will need:

- The Wi-Fi sensor or air-quality device
- A 2.4 GHz Wi-Fi network supported by the device
- A phone or computer that can connect to the device's temporary access point
- The local MQTT broker address, port, and credentials, if MQTT is being used

The access-point name, supported Wi-Fi bands, browser behavior, and available configuration pages may vary by product revision.

## 1. Connect to the device access point

1. Power on the device.
2. If the device starts in access-point setup mode, open the Wi-Fi list on your phone or computer.
3. Connect to the temporary Wi-Fi network advertised by the device.
4. If the access point does not appear, follow the reset procedure for the exact SKU. Reset timing is product-specific.

The supplied setup notes use the local setup address below:

    http://192.168.4.1

If this address does not open, check the product-specific instructions and confirm that your phone or computer is still connected to the device access point.

## 2. Join the local Wi-Fi network

1. Open the device setup page.
2. Scan for available access points.
3. Select the intended Wi-Fi network.
4. Enter the Wi-Fi password.
5. Save the configuration and wait for the device to connect.

For networks with multiple access points using the same SSID, the supplied guide recommends selecting the intended BSSID where that option is available. This can help avoid a device associating with an unintended access point.

After joining the network, the device page should show the address assigned by the router. Use the router's client list or a DHCP reservation to find the device again.

## 3. Configure MQTT

If MQTT is supported by the exact device firmware:

1. Open the device configuration page.
2. Find the MQTT configuration section.
3. Enter the broker hostname or IP address.
4. Enter the broker port.
5. Enter the broker username and password if authentication is configured.
6. Save the settings.
7. Restart the device if the interface requests a restart for the settings to take effect.

The supplied device guide says to enter the broker host without an mqtt:// prefix. Port 1883 appears in the supplied test screenshot; treat it as an example, not a guaranteed default for every deployment.

## 4. Secure the device and broker

- Use unique credentials for the MQTT broker and device web interface.
- Do not expose the device configuration page or MQTT broker directly to the public internet.
- Restrict broker access to the required devices and clients.
- Use encrypted transport where the device firmware and broker configuration support it.
- The supplied materials do not establish TLS support for every device or firmware. Confirm this before using the device on an untrusted network.
- Do not share Wi-Fi passwords, broker credentials, device identifiers, or private network screenshots in public support requests.

## 5. Reset and recovery

The supplied documents contain different reset-hold timings for different device instructions. Do not assume one timing applies to every model. Use the reset procedure printed on the product label or provided in the current SKU-specific manual.

## Troubleshooting

| Symptom | Checks |
| --- | --- |
| Device access point is not visible | Confirm power, wait for startup, and follow the SKU-specific reset procedure |
| Setup page does not open | Confirm the phone or computer is connected to the device access point; verify the setup address for the SKU |
| Device cannot join Wi-Fi | Check password, signal strength, supported Wi-Fi band, and BSSID selection where applicable |
| Device joins Wi-Fi but MQTT is offline | Check broker address, port, credentials, access-control rules, and network reachability |
| Settings do not take effect | Save the configuration and perform the restart required by the firmware |

## Compatibility note

This guide is intentionally generic. Menu names, reset behavior, available settings, and MQTT support must be checked against the exact product model and firmware version.
