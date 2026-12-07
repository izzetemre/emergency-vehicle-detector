<p align="center"><a href="https://izzetemre.github.io/emergency-vehicle-detector/"><img src="install.svg" alt="Install in TheMachine" width="260" height="52"></a></p>

# Emergency vehicle detector

Detects police cars and vans, fire trucks and ambulances in camera images.

A plugin for the TheMachine smart camera app.

## Install

Tap the button above on your phone. Or open TheMachine, go to Plugins, New plugin, and paste this link:

```
https://github.com/izzetemre/emergency-vehicle-detector
```

The app shows what the plugin detects, its size and license before it downloads the model.

## Files

| File | Size | |
|---|---|---|
| `plugin.json` | | Plugin manifest |
| `model.tflite` | 10.6 MB | SHA-256 `ecec4fc17717c877…` |

## Notes

- Preview release. It has not been tested for long periods on real devices; accuracy on your camera may differ.
- Trained mostly on European and North American vehicles. Vehicles with unusual liveries in your country may be missed; country-specific versions may follow.
- Not a safety device.
- The model is an Ultralytics YOLO model, licensed under AGPL-3.0.

## License

AGPL-3.0, see [LICENSE](LICENSE).
