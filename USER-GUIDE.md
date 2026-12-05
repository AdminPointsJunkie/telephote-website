# Telephote user guide

Telephote connects your iPhone camera to Windows over local Wi-Fi or supported USB. The Windows app is portable: extract its complete ZIP and run Telephote.exe. No Windows installer, audio driver, administrator access or security-policy change is part of setup.

[Download the latest release](https://github.com/AdminPointsJunkie/telephote-website/releases/latest) · [Get the iPhone app](https://apps.apple.com/app/telephote/id6839120578) · [Website](https://telephote.co/)

Updated 6 December 2026. Windows **0.5.1** is camera-only: microphone controls and audio setup are absent. Extract the complete ZIP into a new folder and open its top-level **Telephote.exe**; supporting files stay in **app/**. First launch adds a desktop shortcut. Upgrading from 0.5.0 or earlier requires one manual extraction. Any microphone instructions below apply only to Linux development builds, not Windows.

## Set up Windows

1. Download the Windows **portable-x64.zip** asset from the release page.
2. Extract the entire folder to a location you can keep, such as a folder inside Documents. Do not run the EXE from inside the ZIP or move the EXE without its companion files.
3. Open **Telephote.exe**. Its runtime is included.
4. Open Telephote on your iPhone and keep it in the foreground while streaming.

Use Windows 11 x64 and an iPhone supported by the iPhone app. Workplace network and camera rules still apply. If access is blocked, do not change security policy to work around it.

## Connect over Wi-Fi

1. Put the PC and iPhone on the same local network. The PC can use Ethernet if it can reach the phone.
2. In Telephote on Windows, select **Wi-Fi**, select the appropriate local network, and choose **Show QR code**.
3. In Telephote on the iPhone, select **Wi-Fi → Scan PC code** and scan the Windows screen. Use the scanner inside Telephote.
4. Allow local network access on iPhone. Allow camera access when scanning or sharing video.
5. Wait for the live image in the Windows app.

The pairing code expires after two minutes. Generate a fresh code if it expires or pairing fails. Guest networks may prevent devices from reaching each other. Do not post QR codes, pairing links or six-digit codes publicly.

## Connect over USB

USB uses a compatible Apple hardware driver **already present** on the PC. If the PC lacks it, use Wi-Fi; do not install Apple Devices, iTunes or a driver.

1. Connect the unlocked iPhone with a USB data cable.
2. Select USB in both apps. On Windows, use Find/Refresh if the phone is not listed.
3. Start the camera on iPhone. Complete any phone trust prompt.
4. Enter the phone's current six-digit code on Windows and start the connection.

A charging-only cable will not work. Direct USB does not require the two devices to share a Wi-Fi network.

## Use the camera in Teams

1. Enable **Use in Teams and other apps** in Telephote.
2. Keep Telephote open and confirm its live image.
3. Open Teams device settings and choose the Windows camera output, which may be named **AvStream Media Device**.
4. Check the Teams preview before joining your call.

Select your regular headset or PC microphone for meeting audio. Telephote 0.5.0 does not create an iPhone microphone that native Windows Teams can select.

## Adjust the picture

Choose video quality before connecting. Start with 720p; higher resolutions depend on the phone, connection and camera.

After connection, use the camera controls for lens and zoom. Picture controls adjust mirror, rotation, framing and colour. Studio controls provide supported backgrounds and automatic framing. The iPhone preview can differ from the processed Windows output.

Snapshots save an image. Video recording saves video; optional phone microphone recordings are separate WAV files, not an audio track in the video recording.

## Receive and record phone audio

This requires an iPhone companion with microphone support, build 7 or later. An older companion may report that an update is needed.

1. On iPhone, enable Microphone and grant microphone permission. In 0.5.0's companion workflow, do this before starting the camera.
2. Connect the phone. On Windows, open the microphone tab and enable the device microphone.
3. Speak and check the level meter. Choose **Record audio** to save a WAV.
4. Use Mute to silence audio. Full privacy pause also mutes it.

**Recording only** does not create a microphone device in Teams. Selecting a speaker destination plays sound aloud; it does not make the phone selectable as a Teams microphone. No virtual audio driver is included or required as a setup step.

## Independent controls and shortcuts in the next build

The prepared Windows 0.5.1 code adds a first-launch prompt to create a desktop shortcut and a **Telephote folder in Start → All apps**. Accepting creates both for your Windows account; declining is remembered. Keep the portable folder in place so shortcuts keep working.

Independent capture also needs **iPhone build 8**, which still requires Mac compilation, signing and physical-device testing:

- Turn Camera off on iPhone before connecting for a microphone-only session, then enable the microphone on Windows.
- Enable the camera later without reconnecting.
- Turn either source off while leaving the other connected.
- Use Disconnect to end both.
- Copy a Windows pairing link and paste it into Telephote on iPhone if you do not want to use the camera to scan.

These session changes do not provide the still-unfinished native Teams microphone input. Do not treat a working meter or WAV file as proof of Teams microphone support.

## Update Telephote

In updater-enabled Windows builds, choose **Updates → Check for updates → Download update**. Stop the connection and any recording before choosing **Restart & update**. Settings are retained and the previous app folder is kept for recovery.

If updating fails, download the complete portable ZIP, extract it to a new folder and run that copy. Never mix files from different versions. Older builds without an updater need this manual ZIP step once.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| QR pairing times out | Use a fresh code, select the correct PC network, and check that the local network permits device-to-device connections. |
| Camera works in Telephote but is missing in Teams | Enable Use in Teams and other apps, keep Telephote open, and refresh/reopen Teams device settings. Initial Windows camera setup can be slow. |
| No phone microphone in Teams | This is an unfinished Windows feature, not a pairing setting. Use your normal microphone for the call. |
| Phone audio controls are disabled | Check companion microphone support and permission, then connect and enable the microphone on desktop. |
| USB phone is missing | Unlock it, use a data cable, and refresh. Use Wi-Fi if the required hardware driver is absent. |
| Shortcut does not open Telephote | Check that the complete portable folder is still at its original location. |
| App says its package is incomplete | Extract the whole ZIP again into a new folder. |

[Report a problem](https://github.com/AdminPointsJunkie/telephote-website/issues/new) with app versions, phone model, Windows version, connection type and steps to reproduce. Omit pairing codes and personal information.
