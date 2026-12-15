# PlantMon dashboard

Phone dashboard for the PlantMon soil moisture sensor (Seeed XIAO ESP32C3, firmware v1.1+).

**Open it:** https://brandenap1.github.io/plantmon-dashboard/

- iPhone: open the link in **Bluefy** (Safari has no Web Bluetooth).
- Android: open it in **Chrome**.

Tap **Connect to PlantMon** and pick PlantMon from the list. The board only wakes once an hour, so the page keeps retrying. Press RESET on the board to connect right away. The page sends `b` (battery) and `d` (log dump) over the Nordic UART Service, then plots soil moisture and battery voltage.

Timestamps are estimates: the board has no clock, so the newest row is placed at download time and earlier rows are spaced by the logging interval.
