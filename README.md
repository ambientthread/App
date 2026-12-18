# Ambient Thread App (iOS)

An open-source iOS app for customizing how you hear audio through your headphones, built by volunteers for the [Ambient Thread Foundation](https://ambientthread.org).

> **Status: early development.** The app is not yet on the App Store, and features may change or be incomplete.

## Important notice

Ambient Thread App is a general audio-customization tool for listening comfort. It is **not a hearing aid and not a medical device**. It does not diagnose, treat, cure, or compensate for any hearing condition. If you have concerns about your hearing, talk to a qualified hearing professional.

## Planned features

- Left/right balance control
- Mono audio mixing
- Saved presets for different environments (for example a restaurant or a commute)
- Headphone control for supported models, such as noise control modes
- Live microphone-to-headphone audio path, using the iPhone microphone

Features are listed as goals, not promises. See the Issues tab for current progress.

## Supported devices

| Device | Status | Notes |
|---|---|---|
| iPhone [18 Pro, 27.2.1] | Development target | Real device required |
| AirPods Pro (2nd gen) | Testing | Noise control cannot be set by third-party apps; the app works with audio only |
| AirPods Pro (3rd gen) | Testing | Same as above |
| Bose [UltraOpen EarBuds] | Planned | Protocol support under investigation |

Apple does not offer third-party apps a public way to change AirPods settings such as noise control. Where a headphone's settings cannot be changed by an app, Ambient Thread will say so and, where possible, point to the built-in iOS setting instead.

## Safety

Live microphone audio played into headphones can cause feedback (squealing) and unexpectedly loud sound. Start with the volume low, and raise it slowly. Bluetooth headphones also add delay, so live audio will not be perfectly in sync with what you see.

## Building from source

Requirements:

- A Mac with Xcode [27]
- An iPhone running iOS [27.2] or later (the iOS Simulator does not support Bluetooth, so testing needs a real device)
- A free Apple ID is enough to run the app on your own phone

Steps:

1. Clone the repository: `git clone [(https://github.com/ambientthread/App)]`
2. Open `[AmbientThreadApp].xcodeproj` in Xcode.
3. Select your iPhone as the run destination.
4. In *Signing & Capabilities*, choose your own development team.
5. Build and run. Allow Bluetooth and microphone access when prompted.

## Contributing

Volunteers are welcome, including developers, testers, designers, and people with lived experience of hearing differences. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

By contributing, you agree that your contributions are licensed under the Apache License 2.0.

Please do **not** copy code from GPL-licensed projects (including LibrePods) into this repository. Write original code, and tell us if a dependency has a license you are unsure about.

## Reporting problems

Open an issue and include your iPhone model, iOS version, headphone model, and the steps that led to the problem. Please do not include personal health information.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Trademarks

This project is not affiliated with, endorsed by, or sponsored by Apple Inc. or Bose Corporation. Product names and logos belong to their respective owners and are used only to identify compatible devices.

## Contact

Ambient Thread Foundation: [hello@ambientthread.org](mailto:hello@ambientthread.org)
