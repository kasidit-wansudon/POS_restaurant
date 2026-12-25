# POS_restaurant

Despite its name this is not a point of sale. It is a copy of
[Scanner_flutter_image_camera](https://github.com/kasidit-wansudon/Scanner_flutter_image_camera) from April to June 2023,
with no restaurant code in it: it reads a QR code or barcode from a picture or from the camera.

Not maintained. Written with Flutter 3.7.9. Last checked in December 2026 with Flutter 3.47.5: analysis and web build pass. There are no tests.
Android and iOS builds were not tried again. In a browser the app opens, but the `scan` package only works on Android and iOS.

## Run

```sh
flutter pub get
flutter run -d <device>
```
