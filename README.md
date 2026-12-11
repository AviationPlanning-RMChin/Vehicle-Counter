# Vehicle Counter

A tap counter for watching a road. Each tap logs the time and the vehicle type
(Car, Truck, Bus, Motorcycle, Other), and you can export the log as a CSV.
It runs offline on an iPhone once it is installed.

## Install on iPhone (needs internet once)
1. Open https://gavho.github.io/Vehicle-Counter/ in **Safari**.
2. Tap Share → **Add to Home Screen**.
3. Open it from the home screen once. From then on it works with no signal.

Taps are saved on the phone after every tap, so closing the app loses nothing.
Export after each session anyway: deleting the app deletes its data.
Set Settings → Display → Auto-Lock to Never if the screen keeps sleeping.

## Use
- Tap a vehicle button each time one passes. **Undo** removes the last tap.
- The header shows the total, the time since the first tap and vehicles per hour.
- **Export CSV** opens the share sheet: Save to Files, AirDrop or Mail.
- **Clear** deletes the log, after you confirm.

## CSV format
```
timestamp_iso,local_time,type
2026-12-11T14:03:22.418Z,2026-12-11 09:03:22,Truck
```

## Change the vehicle types
Edit the `TYPES` list at the top of the script in `index.html`. If you change any
file, bump `CACHE` in `sw.js` (`v1` → `v2`) so installed copies pick up the change.

## Run locally
`python -m http.server 8000`, then open http://localhost:8000.
