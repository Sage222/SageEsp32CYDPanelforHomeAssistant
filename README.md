CYD Panel — ESPHome Touchscreen Control Panel
An ESP32-based 2.8" touchscreen control panel (Sunton/CYD-style board, ESP32-2432S028R clone) running ESPHome with an LVGL UI. Provides four physical on-screen buttons that trigger Home Assistant automations, plus a live diagnostics footer.

Hardware
Board: ESP32 MCU 2.8" Smart Display (AliExpress, SHCHV / Sunton-style clone)

Display: ILI9341, 240×320 SPI TFT LCD

Touch: XPT2046 resistive touch controller

Functionally equivalent to the well-known "Cheap Yellow Display" (ESP32-2432S028R)

Pinout
Function	Pin
Display CLK	GPIO14
Display MOSI	GPIO13
Display MISO	GPIO12
Display CS	GPIO15
Display DC	GPIO2
Backlight (PWM)	GPIO21
Touch CLK	GPIO25
Touch MOSI	GPIO32
Touch MISO	GPIO39
Touch CS	GPIO33
Touch IRQ	GPIO36
Features
4-button LVGL grid — "Fix HDR", "HDMI Laptop", plus two general-purpose buttons, each a distinct color

HA event entities — each button exposes a native event.* entity, using the modern "Event Received" automation trigger (no raw event-bus wiring needed)

Press feedback — buttons flash white for 3 seconds on tap, then revert to their assigned color, confirming the touch registered before Home Assistant even responds

Live stats footer — WiFi signal (dBm), IP address, uptime, and free heap memory, refreshed every 30 seconds

Controllable backlight — exposed to HA as light.cyd_panel_backlight; supports on/off, dimming, and scheduled automation (e.g. auto-off 11pm–7am)

Home Assistant Setup
Flash the panel via the ESPHome dashboard/CLI using secrets.yaml for wifi_ssid, wifi_password, and api_encryption_key.

Add the device in HA under Settings → Devices & Services → ESPHome (auto-discovered).

Enable "Allow the device to perform Home Assistant actions" on the device entry — required for on-screen buttons to fire events.

Create automations: Add Trigger → Device → CYD Panel → [Button N] → Event Received.

(Optional) Add a scheduled automation to toggle light.cyd_panel_backlight off overnight.

Version History
Version	Change
v1.0	Initial LVGL 4-button layout, homeassistant.event triggers
v1.1	Fixed duplicate top-level spi: key (merged into one list)
v1.2	Added required invert_colors option to display.ili9xxx
v1.3	Migrated touch calibration to nested calibration: block (current XPT2046 schema)
v1.4	Switched from raw homeassistant.event bus events to native ESPHome event: entities (HA 2026.7 "Event Received" trigger support)
v1.5	Relabeled buttons ("Fix HDR", "HDMI Laptop"), fixed grid centering/margins, added per-button colors and centered label text
v1.6	Added 3s press-flash feedback via script: + lvgl.widget.update; added diagnostics footer (WiFi/IP/uptime/heap)
v1.7	Removed invalid update_interval from debug.free sub-sensor
v1.8	Footer labels switched to align: LEFT_MID for reliable vertical centering
Known Considerations
Touch calibration values (x_min/x_max/y_min/y_max) are unit-specific — recalibrate via esphome logs while tapping screen corners if touch tracking feels off.

Some board batches ship with ST7789 instead of ILI9341 — check the board's rear label if colors render incorrectly.

ESP32 has no true "CPU load" metric (no OS scheduler); free heap is used instead as the closest meaningful health indicator.
