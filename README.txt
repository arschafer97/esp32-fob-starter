ESP32 Fob Starter

Remote start your vehicle from Home Assistant with a spare key fob and a cheap ESP32. No aftermarket remote start kit, no wiring into the vehicle, no subscription.

The ESP32 sits next to a spare fob and presses its Lock and Remote start buttons through two small transistors, the same way your finger would. The ESPHome firmware gives you a Start vehicle button in Home Assistant.

We built this for a 2016 Chevrolet Colorado with a GM 4-button fob, and it has been in daily use since December 2026. Other fobs should work too, as long as the buttons are ground-referenced (step 3 of the build guide shows how to check). If you get it working on another vehicle, open an issue and let us know the make, model and year.

Read the safety notes below before you build it.


What you need

- A vehicle with factory remote start on the fob. The fob has to start it when you press the buttons by hand.
- A spare fob that's paired to the vehicle. It stays with the ESP32 for good.
- An ESP32 dev board. We used an ESP32-WROOM-32 DevKit (30-pin).
- 2 PN2222 transistors and 2 1k resistors (or 2 PC817 optocouplers and 2 330 ohm resistors, depending on your fob).
- Thin wire, solder and heat-shrink.
- A USB power supply and cable.
- Home Assistant with the ESPHome add-on, to flash and use it.
- Optional: the 3D printed holder in the case folder.

If you already have the spare fob, the rest is about $15.


How it works

When you press Start vehicle, the ESP32 does what you would do with the fob: presses Lock a few times, then holds Remote start for a few seconds. The number of presses and the timings are settings at the top of the ESPHome file, so you can match your vehicle.

The firmware has a few safeties of its own:
- It only runs one start at a time.
- It waits 30 minutes between starts.
- Both outputs are off when it boots.
- It never holds Remote start for more than 8 seconds.
- Unlock and Panic are never wired, so it can't unlock the vehicle.


What's in here

docs/BUILD.pdf                 the build guide: wiring, flashing, testing, troubleshooting
docs/wiring.png                wiring diagram
docs/photos/                   photos of our build
esphome/fob-starter.yaml       the ESPHome firmware
esphome/secrets.example.yaml   template for your Wi-Fi and keys (copy to secrets.yaml)
case/                          printable holder (STL files)


Safety

- Never start the vehicle in a closed garage. Exhaust can kill. Open the door first, or only use this with the vehicle parked outside.
- Don't use this with keyless "smart key" vehicles (push-button start, unlocks when you walk up). A fob left in range all the time could let anyone open and drive the vehicle.
- The finished device is a working key fob. Mount it somewhere out of sight, inside your locked garage or house.
- Never wire the Unlock or Panic buttons.
- Keep the ESPHome API key and OTA password set, and don't expose the device to the internet.
- Some places have rules about leaving a vehicle idling. Check yours.

Factory remote start still has its own protections: the engine shuts off after about 10 minutes, and the vehicle stays locked and can't be driven without the key.

You build and use this at your own risk.


License

MIT, see the LICENSE file.
