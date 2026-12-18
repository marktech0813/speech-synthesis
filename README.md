# Speech Synthesis

Offline Android app (Java): speak into the mic → editable English text → play back with a chosen voice personality. No internet required after install.

![App screenshot](docs/screenshot.png)

## Features

- **Offline STT** — bundled [Vosk](https://alphacephei.com/vosk/) English model
- **Offline TTS** — bundled [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) + Piper voices (Amy / Norman)
- **Voice types** — Child, Teen, Male, Female, Elderly (model + speaking-rate mapping)
- **Editable transcript** — fix recognition before playback
- **Mic-only permission** — no `INTERNET` permission

## Requirements

- Android Studio Ladybug+ or JDK 17
- Android SDK 35
- Device/emulator: API 24+, `arm64-v8a` / `armeabi-v7a` / `x86_64`

## Build

```bash
# optional: point SDK path (ignored by git)
echo "sdk.dir=/path/to/Android/Sdk" > local.properties

./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Open the project folder in Android Studio and run on a device/emulator.

## Usage

1. Wait until status shows **Ready**
2. Tap the mic, speak English, tap again to finish
3. Edit the transcript if needed
4. Pick a voice type
5. Tap **Play it back**

### Optional debug: recognize from a WAV file

For emulator testing without a live mic (same Vosk path as the mic):

```bash
# copy a 16-bit PCM WAV into the app files dir, then:
adb shell am start -n com.example.speechsynthesis/.MainActivity \
  --es recognize_wav /data/data/com.example.speechsynthesis/files/stt-input.wav
```

## Project layout

```
app/src/main/java/com/example/speechsynthesis/
  MainActivity.java          UI + wiring
  OfflineSpeechEngine.java   Vosk STT (mic + WAV)
  OfflineTtsEngine.java      sherpa-onnx / Piper TTS
  VoiceType.java             voice personality mapping
  AssetCopier.java           asset → filesDir sync
app/src/main/assets/
  model-en-us/               Vosk English model
  tts/amy|norman|espeak-ng-data/
app/libs/sherpa-onnx-1.12.15.aar
```

## Notes

- First launch unpacks models into app-private storage (can take a few seconds).
- Child / Teen / Female use the Amy voice; Male / Elderly use Norman, with different speeds.
- APK is large (~150MB+) because models are bundled for full offline use.

## License

App code: MIT (see [LICENSE](LICENSE)).

Third-party models and libraries retain their own licenses — see [NOTICE](NOTICE).
