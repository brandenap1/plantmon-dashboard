# PlantMon dashboard

Phone dashboard for the PlantMon soil moisture sensor (Seeed XIAO ESP32C3, firmware v1.1+).

**Open it:** https://brandenap1.github.io/plantmon-dashboard/

- iPhone: open the link in **Bluefy** (Safari has no Web Bluetooth).
- Android: open it in **Chrome**.

Tap **Connect to PlantMon** and pick PlantMon from the list. The board only wakes once an hour, so the page keeps retrying. Press RESET on the board to connect right away. The page sends `b` (battery) and `d` (log dump) over the Nordic UART Service, then plots soil moisture and battery voltage.

Timestamps are estimates: the board has no clock, so the newest row is placed at download time and earlier rows are spaced by the logging interval.

## Keep updating

Tick **Keep updating** after the first Connect. The page waits most of the logging interval, then reconnects at the board's next wake and downloads the log again, so new readings appear each hour without pressing RESET.

- The page has to stay open in the foreground with the screen on. iPhone suspends pages in the background or when the screen locks, so set Settings > Display & Brightness > Auto-Lock to Never while you use it, ideally with the phone on a charger.
- Each update keeps the board awake for a few seconds to send the full log, which costs it extra battery. Leave it on for a day or two at a time, not permanently.
