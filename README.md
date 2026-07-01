# CipherSend

A privacy-first messaging platform designed to give users complete ownership of their digital identity and communications.

## Features

### Core Features
- **Anonymous Usernames** - No phone numbers or email addresses required
- **Device-Generated Cryptographic Identity** - Each user generates their own crypto identity
- **End-to-End Encryption** - All messages are encrypted
- **Minimal Metadata Collection** - Privacy by design
- **Peer-to-Peer Communication** - Direct messaging when possible
- **Relay Fallback** - Fallback relay when P2P not available
- **Secure Storage** - Encrypted local database
- **Secure Vault** - PIN + Fingerprint protection

### Planned Features
- Decentralized communication
- File transfer
- Voice & video calls
- Group chats
- Multi-device support
- Self-destruct messages
- Security dashboard

## Tech Stack

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose
- **Architecture:** MVVM + Hilt
- **Encryption:** Tink + Bouncy Castle
- **Database:** Room + DataStore
- **Networking:** Retrofit + OkHttp

## Minimum Requirements

- **Minimum SDK:** API 28 (Android 9 Pie)
- **Target SDK:** API 35 (Android 15)
- **Android Studio:** Latest version

## Getting Started

1. Clone the repository: `git clone https://github.com/nishant2007211-dev/CipherSend.git`
2. Open in Android Studio
3. Wait for Gradle sync to complete
4. Run on emulator or device

## Project Structure

```
CipherSend/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/ciphersend/
│   │   │   │   ├── ui/
│   │   │   │   ├── data/
│   │   │   │   ├── domain/
│   │   │   │   ├── di/
│   │   │   │   └── MainActivity.kt
│   │   │   └── res/
│   │   └── test/
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## Security

- End-to-end encrypted communications
- Device-generated cryptographic identities
- Encrypted local storage
- No user data collection
- Biometric + PIN unlock for Secure Vault

## License

MIT License - See LICENSE file for details

## Contributing

Contributions are welcome! Feel free to submit issues and pull requests.
