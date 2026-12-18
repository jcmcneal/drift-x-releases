# Drift X

Drift X is a rowing game for Android. Row past cherry blossoms in Petal Bay or under the northern lights in Polar Sound. Each of the five landscapes has its own wildlife and sounds.

## Watch the trailer

Row through all five landscapes in 40 seconds. Turn up the sound for the wind and bells of Polar Sound, tuned to A4 = 432 Hz.

The trailer shows Adaptive Journey responding to a simulated heart rate and gives a first look at Harbor Lights, a guided route coming in the next update.

https://github.com/user-attachments/assets/50fe7c36-72b1-4a65-b826-755f3d0ac0fc

**[Download Drift X for Android](https://github.com/jcmcneal/drift-x-releases/releases/latest/download/Drift-X.apk)** · [Release notes and checksums](https://github.com/jcmcneal/drift-x-releases/releases/latest)

## Install with an AI agent

Use an agent that can run commands on your computer. If your agent already has an authorized USB or Wi-Fi debugging connection, [skip to the prompt](#give-your-agent-the-install-prompt).

### Enable USB debugging on the rower

Your agent uses Android Debug Bridge (ADB) to install Drift X. The first time you connect, you’ll need to turn on **USB debugging** in **Developer options**. Leave the rower idle during setup.

1. **Open Android Settings.** On Crew’s profile screen, tap the **gear** in the upper right. Under **System**, tap **Date & Time**. If you see a magnifying glass, tap it and search for **Build number**. You don’t need to change the clock.
2. **Show Developer options.** Select **Build number** in the results. On the **About tablet** screen, tap **Build number** seven times. Enter your screen lock PIN if prompted. Crew’s **App build number** is a different setting.
3. **Turn on USB debugging.** Search Android Settings for **Developer options** or go to **System → Advanced → Developer options**. Turn on **USB debugging** and confirm. Leave **OEM unlocking** off.
4. **Connect your computer.** Use a USB data cable. When the display asks **Allow USB debugging?**, tap **Allow** only if you recognize the computer. The prompt may appear when your agent first connects.

If you already have Drift X, tap **DRIFT X → Tablet settings → Android settings → About tablet**. Menus vary by display. If you can’t reach Android Settings, check your model’s instructions before continuing.

You can turn USB debugging off after installation. Drift X doesn’t need it for rowing or in-app updates. [Android’s Developer options guide](https://developer.android.com/studio/debug/dev-options#enable) covers other menu layouts.

### Give your agent the install prompt

Copy this into your agent’s chat.

```text
Install the latest stable version of Drift X on my rower using the
“Installation guide for agents” in the public README at
https://raw.githubusercontent.com/jcmcneal/drift-x-releases/main/README.md

Verify the download and keep my saved progress.
Ask before changing my Home app or enabling the Just Row overlay.
Open the preview, leave it there and tell me what you verified.
```

[See the steps your agent will follow](#installation-guide-for-agents). You can keep your current Home app and try the preview without granting accessibility access.

## Your first row

Drift X is designed for a 1920 × 1080 rowing display running Android 10. You’ll need **Just Row** in the Crew app for the boat to follow your strokes.

1. If you’re installing Drift X yourself, open the [APK](https://github.com/jcmcneal/drift-x-releases/releases/latest/download/Drift-X.apk) on the display while the rower is idle. Launch Drift X to explore the landscapes with simulated strokes.
2. For live rowing, tap **DRIFT X → Enable overlay** and turn on **Drift X · Just Row** in Android’s accessibility settings. If the menu says **Overlay on**, you’re ready.
3. Tap **Start Rowing** in Drift X. If Just Row doesn’t open automatically, select it in Crew.
4. To end your workout, tap **Show Crew** and finish the row there.

## Choose a course

Row at your own pace or tap **Guided row** to pick a destination.

- **Beacon Crossing** takes you to Beacon Cove in 15 minutes of rowing. Light three beacons along the way and rest whenever you like.
- **Adaptive Journey** guides adults through a 30-minute row to Stillwater Bay. When Crew shows your heart rate, the guide uses your zones to suggest when to hold your pace or ease off. You can also row by feel.

## Why does Drift X need accessibility access?

Drift X displays the game over Just Row and uses the numbers on Crew’s screen to move your boat. With your permission, it can also open Just Row and select a **Row Feel** preset when you ask. Crew controls the rower.

Your workout data stays on the display. You can turn off access in Android settings at any time and still use the preview. If Crew changes its screens, some features may stop working.

## Updates

Drift X checks for updates every 12 hours while its home screen is open. You can also tap **DRIFT X → Software updates** to check now. You don’t need a GitHub account.

Drift X checks the file and its signature before asking you to install it. If you’re in the middle of a workout, finish your row first.

## Installation guide for agents

<details>
<summary>Connect to the rower, verify the APK and set up Drift X</summary>

### 1. Identify the rower

Confirm the rower is idle. Keep the handle parked throughout setup. Don’t start a workout, change resistance, uninstall apps or clear data.

Use [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) for `adb` and [SDK Build Tools](https://developer.android.com/tools/releases/build-tools) for `apksigner` and `aapt2`. The examples use Bash with these tools on PATH.

Run `adb devices -l`. For Wi-Fi, use `adb connect HOST:PORT` only with an address the owner provides for an existing debugging connection. If no device appears, check the data cable and walk the owner through [enabling USB debugging on the rower](#enable-usb-debugging-on-the-rower). If ADB says `unauthorized`, wait for the owner to approve the prompt on the display.

Use only a rower listed with the status `device`. If the target is unclear, ask the owner. Set `serial` to its exact ADB serial and keep using `-s "$serial"` for every device command.

```bash
adb -s "$serial" shell getprop ro.product.device
adb -s "$serial" shell getprop ro.build.version.sdk
adb -s "$serial" shell wm size
user_id=$(adb -s "$serial" shell am get-current-user | tr -d '\r')
echo "Active user $user_id"
adb -s "$serial" shell pm path --user "$user_id" com.truerowing.crew
adb -s "$serial" shell pm path --user "$user_id" dev.driftx.live
```

The tested setup is `foenix_h`, Android 10 (API 29), 1920 × 1080, user 0. Stop if Android is older than 10. For a different model, display, Android version or active user, explain the difference and confirm the target before proceeding. If a package lookup returns no path, check whether that app is installed for this user. If Crew is missing, explain that only the preview will work.

### 2. Verify the latest release

Save this block as a Bash script and run it in a fresh temporary directory. It requires Java, `curl`, `jq` and `shasum`. It retrieves the public release, checks the file against GitHub’s SHA-256 digest and verifies the Android signing certificate, package and version. **Stop if any check fails.**

```bash
set -euo pipefail
repo=jcmcneal/drift-x-releases
apk=Drift-X.apk
pin=a4815a2723ec2c1339f5c556bb3ad0837ad1ac43f300e3232b4d713c93f68a14

curl -fsSL "https://api.github.com/repos/$repo/releases/latest" -o release.json
tag=$(jq -er 'select(.draft == false and .prerelease == false) | .tag_name' release.json)
[[ "$tag" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || exit 1
asset=$(jq -ce '[.assets[] | select(.name == "Drift-X.apk" and .state == "uploaded")]
  | select(length == 1) | first' release.json)
code=$(jq -er '.label | capture("^Build (?<n>[1-9][0-9]*)$").n' <<< "$asset")
digest=$(jq -er '.digest' <<< "$asset")
[[ "$digest" =~ ^sha256:[0-9a-f]{64}$ ]] || exit 1

curl -fsSL "https://github.com/$repo/releases/download/$tag/$apk" -o "$apk"
echo "${digest#sha256:}  $apk" | shasum -a 256 -c -
signer=$(apksigner verify --min-sdk-version 29 --print-certs "$apk" |
  sed -n 's/^Signer #[0-9]* certificate SHA-256 digest: //p')
test "$signer" = "$pin" || exit 1
package=$(aapt2 dump badging "$apk" | sed -n '1p')
[[ "$package" = "package: name='dev.driftx.live' versionCode='$code' versionName='${tag#v}'"* ]] || exit 1
echo "Verified Drift X $tag (build $code)"
```

### 3. Install or update

If Drift X is already installed, inspect `adb -s "$serial" shell dumpsys package dev.driftx.live` for the installed `versionCode`. Skip installation if it matches. Stop if it’s newer or the signing identities conflict. Never uninstall to resolve a failed update.

Run **only the applicable command** from the directory containing the verified APK.

| Situation | Command |
| --- | --- |
| First install | `adb -s "$serial" install --user "$user_id" Drift-X.apk` |
| Older version installed | `adb -s "$serial" install -r --user "$user_id" Drift-X.apk` |

Check for `Success`, confirm the installed version with `dumpsys package`, then open the preview.

```bash
adb -s "$serial" shell am start -W --user "$user_id" -n dev.driftx.live/.Setup
adb -s "$serial" shell dumpsys window | grep mCurrentFocus
```

Expect `Status: ok` and `dev.driftx.live` in focus. Confirm that the animated preview appears before making any optional changes.

### 4. Set up only the options the owner wants

**Home app.** Explain that pressing Home will open Drift X. With the owner’s approval, note the current Home app, set Drift X as the default, then press Home and verify that `dev.driftx.live/.Setup` opens.

```bash
adb -s "$serial" shell cmd package resolve-activity --brief --user "$user_id" \
  -a android.intent.action.MAIN -c android.intent.category.HOME
adb -s "$serial" shell cmd package set-home-activity --user "$user_id" dev.driftx.live/.Setup
adb -s "$serial" shell input keyevent KEYCODE_HOME
adb -s "$serial" shell dumpsys window | grep mCurrentFocus
```

To switch back, use **DRIFT X → Tablet settings → Home app** and select the previous launcher.

**Just Row overlay.** Explain what the [accessibility service](#why-does-drift-x-need-accessibility-access) can read and control. If the owner opts in, guide them through **DRIFT X → Enable overlay → Drift X · Just Row** and let them confirm Android’s permission prompt. Leave other accessibility services alone. Check for **Overlay on** in the Drift X menu or look for **Drift X · Just Row** under bound services in `adb -s "$serial" shell dumpsys accessibility`.

Return to the preview. Report the installed version, whether Home and the overlay are enabled, and anything the owner still needs to do. Only the owner should start the first workout.

</details>
