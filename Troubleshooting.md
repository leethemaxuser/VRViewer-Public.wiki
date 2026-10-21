# Troubleshooting VRViewer

This page covers common issues when installing, launching, and using VRViewer.

If your issue isn't covered here, [[open a bug report](https://github.com/leethemaxuser/VRViewer-Public/issues/new/choose)](https://github.com/leethemaxuser/VRViewer-Public/issues/new/choose).

Before reporting a problem, make sure you're using the latest version of VRViewer and review the relevant steps below.

## Table of Contents

- [[VRViewer won't launch](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#vrviewer-wont-launch)](#vrviewer-wont-launch)
- [[The viewer displays a black screen](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#the-viewer-displays-a-black-screen)](#the-viewer-displays-a-black-screen)
- [[OpenXR source isn't working](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#openxr-source-isnt-working)](#openxr-source-isnt-working)
- [[SteamVR source isn't working](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#steamvr-source-isnt-working)](#steamvr-source-isnt-working)
- [[The image is incorrect or distorted](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#the-image-is-incorrect-or-distorted)](#the-image-is-incorrect-or-distorted)
- [[VRViewer crashes or freezes](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#vrviewer-crashes-or-freezes)](#vrviewer-crashes-or-freezes)
- [[Performance or latency problems](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#performance-or-latency-problems)](#performance-or-latency-problems)
- [[Installation or update problems](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#installation-or-update-problems)](#installation-or-update-problems)
- [[Collecting information for a bug report](https://chatgpt.com/c/6ad111ef-944c-83ea-92ad-122a86ff075e#collecting-information-for-a-bug-report)](#collecting-information-for-a-bug-report)

---

## VRViewer won't launch

If VRViewer fails to open or closes immediately:

1. Confirm that your Windows version meets the application's system requirements.
2. If Windows displays a security warning, verify that you downloaded the installer from an official LTM Technologies source before proceeding.
3. Try launching VRViewer again and note any error message.
4. If the problem began after an update, note the previous and current versions.
5. Restart Windows if the application or a related VR runtime appears stuck.

If the application still won't launch, [[open a bug report](https://github.com/leethemaxuser/VRViewer-Public/issues/new/choose)](https://github.com/leethemaxuser/VRViewer-Public/issues/new/choose) and include the error message, VRViewer version, and relevant logs.

## The viewer displays a black screen

A black screen can indicate that the selected source isn't producing an image or that the source hasn't initialized successfully.

1. Confirm that the application or VR runtime you're trying to capture is running.
2. Open VRViewer and check which source is selected.
3. If another source is available, select it to help determine whether the problem is specific to one source.
4. Close and reopen VRViewer, then try again.
5. Note whether the viewer remains black, displays an error, or begins working after switching sources.

When reporting this issue, include the selected source, the VR runtime in use, and whether the problem occurs with every source or only one.

## OpenXR source isn't working

If the OpenXR source doesn't initialize or display an image:

1. Confirm that your intended OpenXR runtime is installed and functioning.
2. Launch the VR application you want to view and verify that it works normally.
3. Check whether the problem affects all OpenXR applications or only one.
4. Record the name and version of the active OpenXR runtime.
5. Restart the affected application and VRViewer, then test again.

If the problem persists, include your headset, OpenXR runtime, runtime version, and any error messages in your report.

## SteamVR source isn't working

If the SteamVR source doesn't initialize or display an image:

1. Confirm that SteamVR is installed and launches successfully.
2. If your setup requires a headset or an active VR session, verify that it is connected and running.
3. Launch the VR application and confirm that SteamVR is operating normally.
4. Restart SteamVR and VRViewer, then try selecting the SteamVR source again.
5. Record any error messages and whether SteamVR reports that the headset or server is unavailable.

Some errors may depend on how SteamVR is configured and whether a usable VR session is active.

## The image is incorrect or distorted

If the image appears stretched, cropped, incorrectly positioned, or otherwise distorted:

1. Record which source is being used.
2. Check whether the problem occurs in every application or only one.
3. If you're using custom presentation or stereo-blending settings, note those settings.
4. If possible, return to your previous known-working configuration and test again.
5. Capture a screenshot of the issue, if doing so is practical.

For stereo-blending issues, include the relevant overlap, blend position, and blend width values, if applicable.

Avoid changing multiple settings at once. Changing one setting at a time makes it easier to identify the cause.

## VRViewer crashes or freezes

If VRViewer stops responding or closes unexpectedly:

1. Record what you were doing immediately before the problem occurred.
2. Note whether the crash happens at startup, while switching sources, or during normal viewing.
3. Check whether the problem can be reproduced consistently.
4. Restart VRViewer and the affected VR runtime.
5. If the issue continues, capture any error message or relevant Windows crash information.

If the entire PC restarts or shuts down, mention that explicitly. A whole-system restart is different from an application-only crash.

## Performance or latency problems

If VRViewer or your VR experience becomes slow, stutters, or develops increased latency:

1. Check whether the problem occurs continuously or only at specific times.
2. Close unnecessary applications and background recording or streaming tasks for a comparison test.
3. Check whether the issue occurs with one source or multiple sources.
4. Record your GPU, headset, VR runtime, and any relevant capture or streaming software.
5. If you use performance overlays, include the measurements that change when the issue occurs.

Describe whether the problem affects VRViewer's displayed image, the underlying VR application, or both.

## Installation or update problems

If installation fails or an update doesn't work as expected:

1. Verify that you downloaded the installer from an official source.
2. Record the installer version and any error messages.
3. Check whether VRViewer is currently running and close it before trying the installation again.
4. If the problem began after an update, record the previous and new versions.
5. Do not delete application data or configuration files as a troubleshooting step unless instructed to do so.

If the installer fails repeatedly, include the Windows version and the exact error message in your report.

## Collecting information for a bug report

If none of the steps above resolves your issue, [[submit a bug report](https://github.com/leethemaxuser/VRViewer-Public/issues/new/choose)](https://github.com/leethemaxuser/VRViewer-Public/issues/new/choose).

Please include as much of the following information as you can:

- **VRViewer version:** The version you're running.
- **Windows version:** Your Windows edition and version.
- **Headset:** The VR headset you use, if applicable.
- **OpenXR runtime:** The active runtime, if applicable.
- **SteamVR version:** If SteamVR is involved.
- **Selected source:** OpenXR, SteamVR, Test, or another available source.
- **Steps to reproduce:** The sequence of actions that triggers the issue.
- **Expected behavior:** What you expected to happen.
- **Actual behavior:** What happened instead.
- **Logs and screenshots:** Relevant errors or evidence, with sensitive information removed.

### Protect your privacy

GitHub issues in this repository are public. Do not post passwords, license keys, private access tokens, personal information, or unredacted logs containing sensitive data.

If you're unsure whether a log is safe to share, describe the error first and ask before posting the full file.

Thank you for helping improve VRViewer!