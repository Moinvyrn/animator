# Animator AI (Flutter client)

A Flutter front end for a photo-animation service: pick a "driving" video and a portrait photo, and send both to a backend that animates the portrait to follow the motion in the video.

![Flutter](.github/badges/flutter.svg)
![Dart](.github/badges/dart.svg)
![Platform](.github/badges/platform-android-ios.svg)
![License](.github/badges/license-mit.svg)

> Prototype. This repo contains only the mobile client. The animation backend is not included, and the app currently prints the server's response to the console rather than showing the result.

## Features

- Upload cards for the driving video (1:1 aspect ratio) and the portrait image, each with a bottom sheet to choose **Gallery** or **Camera** (`image_picker`).
- Upload cards change colour once a file has been picked.
- **Animate** sends both files as a `multipart/form-data` POST (`driving_video`, `input_image`) to the backend; **Clear** resets the inputs.
- Collapsible "Animation Instructions" section.
- Built-in sample video with play/pause controls (`video_player`) to show what the output looks like.

## What the code demonstrates

- Picking images and videos from the gallery or camera with `image_picker`.
- Building and sending a multipart file upload with the `http` package.
- Playing a bundled video asset with `VideoPlayerController.asset`.
- An auto-scrolling image carousel widget (`PageView` + `Timer`) in `widgets/image_scroller.dart` (written but not yet placed on the main screen).

## Tech stack

Flutter, Dart, http, image_picker, video_player, google_fonts.

## Project structure

```
lib/
├── main.dart                 # app entry, opens the dashboard
├── dash_board.dart           # upload UI, picker bottom sheets, multipart upload
├── widgets/
│   ├── vedio.dart            # sample video player with play/pause
│   └── image_scroller.dart   # auto-scrolling image carousel
└── assets/                   # sample video, carousel images, background
```

## Getting started

```bash
git clone https://github.com/Moinvyrn/animator.git
cd animator
flutter pub get
flutter run
```

The backend URL is hard-coded in `lib/dash_board.dart` as a local network address (`http://192.168.1.8:8000/api/media/`). Point it at your own server that accepts `driving_video` and `input_image` fields. Plain `http://` URLs need cleartext traffic enabled on Android and an App Transport Security exception on iOS.

Known gaps: the iOS `Info.plist` does not yet declare the camera, microphone and photo library usage descriptions that `image_picker` needs, and the main Android manifest has no `INTERNET` permission (debug builds still get it from the debug manifest). Add these before building a release.

## About

Built by Mueen Aly, a mobile developer working with Flutter, Swift and Kotlin.
Portfolio: https://portfolio.mwien.com · GitHub: https://github.com/Moinvyrn

## License

[MIT](LICENSE)
