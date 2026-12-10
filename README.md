# DroneCam

An FPV drone you fly in Assetto Corsa with your radio or a gamepad (Xbox and PlayStation pads work too).
Real-spec quad physics, acro / angle / hover modes, Betaflight-style rates, VR goggles view with OSD,
HD / analog / GoPro video looks, drone colours and LEDs, and other pilots' drones online.

## ⬇ [Download DroneCam](https://github.com/crabman823/dronecam/releases/latest/download/DroneCam.zip)

Needs **Custom Shaders Patch 0.2.x or newer**. Content Manager is the easy way to install it.

## Install

- **Content Manager:** drag `DroneCam.zip` onto the Content Manager window and click Install.
- **By hand:** copy the `DroneCam` folder from the zip into `assettocorsa\apps\lua\`, so you end up with
  `assettocorsa\apps\lua\DroneCam\manifest.ini`.

In game, open the app bar on the right and click **Drone Cam**. Your settings live in
`Documents\Assetto Corsa\cfg\DroneCam`, so installing a newer version never wipes them.

## First flight

1. **Input tab:** pick your radio or gamepad, then calibrate the sticks.
   - Xbox controller: pick **"Xbox / gamepad 1"**. The sticks are set up for you.
   - Left-handed: click **"Lefty: swap sticks"** to put throttle on the right stick.
2. **Drone tab:** pick a drone.
3. **Fly tab:** Launch.

The full manual is `DroneCam\README.md` inside the download.

## Flying with friends

Everyone joins the same server.

- **On a server with the DroneCam server kit**, everyone sees the drones without installing anything,
  and pilots join in the "DroneCam FPV Pilot" car (Content Manager downloads it for them).
- **On other servers**, only players who have DroneCam installed see the drones.

**Hosting a server?** Get the
[DroneCam server kit](https://github.com/crabman823/dronecam-server/releases/latest/download/DroneCam_server_kit.zip):
unzip it, double-click `Install DroneCam.bat`, restart your server. `Remove DroneCam.bat` takes it out again.

## Something went wrong?

Tell me what you were doing and send `Documents\Assetto Corsa\cfg\DroneCam\debug.txt`
(grab it right after the problem). A screenshot of any red error text in the DroneCam window helps too.

## Credits

Track collision and car-synced position updates are adapted from
[sug44's FpvDrone for AC](https://github.com/sug44/FpvDroneForAC) (MIT licence, included in the download as
`LICENSE-sug44-FpvDrone.txt`).
