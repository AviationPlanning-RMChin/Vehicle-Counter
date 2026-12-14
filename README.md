# Vehicle Counter

A tap counter for watching a road. Each tap logs the time and the vehicle type
(Truck or Other), and you can export the log as a CSV.
It runs offline on an iPhone once it is installed.

## Install on iPhone (needs internet once)
1. Open https://AviationPlanning-RMChin.github.io/Vehicle-Counter/ in **Safari**.
2. Tap Share → **Add to Home Screen**.
3. Open it from the home screen once. From then on it works with no signal.

Taps are saved on the phone after every tap, so closing the app loses nothing.
Export after each session anyway: deleting the app deletes its data.
Set Settings → Display → Auto-Lock to Never if the screen keeps sleeping.

## Use
- Tap a vehicle button each time one passes. **Truck** is a truck driving past.
- **Park · Roadside** / **Park · Dock**: a truck has stopped. It gets a number (T1, T2…) and a
  live timer card. The most recently parked truck is at the top;
  tap **Newest first** / **Oldest first** to flip the order.
  - **Search notes** shows only the parked trucks whose notes contain what you type. Parking a truck clears the search.
  - Tap a colour dot (the rainbow one opens a colour picker) and type in the Notes box (company, plate, trailer…) to tell trucks apart. Both optional; notes save as you type.
  - Tap **Left** when it drives off. **✕** removes a card if it didn't actually park.
  - Timers run from the saved start time, so refreshing, locking the phone or switching apps
    never stops or resets them.
- **Undo** reverses the last action: a tap, a park, or a Left (the truck goes back on the clock).
- The header shows the total, how many trucks are parked now, and vehicles per hour.
- **Export CSV** opens the share sheet: Save to Files, AirDrop or Mail.
- **Clear** deletes everything, after you confirm.

## CSV format
One row per vehicle. Parked trucks also count as Trucks.
```
id,type,activity,location,truck,colour,start_iso,start_local,end_iso,end_local,parked_minutes,notes
1,Other,passing,,,,2026-12-11T15:01:02.000Z,2026-12-11 10:01:02,,,,
2,Truck,parked,Dock,T1,Red,2026-12-11T15:02:10.000Z,2026-12-11 10:02:10,2026-12-11T15:20:40.000Z,2026-12-11 10:20:40,18.50,"FedEx, 53ft trailer"
```
Colours chosen with the picker export as a hex code such as `#ff8800`.
A truck still parked when you export shows `still parked` in `parked_minutes`.

## Change the vehicle types
Edit the `TYPES` (count buttons) or `COLOURS` (truck colour dots) lists at the top of the
script in `index.html`. If you change any file, bump `CACHE` in `sw.js` (for example `v3` → `v4`)
so installed copies pick up the change.

## Run locally
`python -m http.server 8000`, then open http://localhost:8000.
