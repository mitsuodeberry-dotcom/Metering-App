[README.md](https://github.com/user-attachments/files/36850907/README.md)
# Meter (Android)

Real-time **system-audio analyzers** for Android, built for Samsung Multi Window (split screen,
pop-up view) on a Galaxy S25+. Four analyzers are pages you swipe between, left or right (it wraps):

1. **Loudness**: momentary / short-term / integrated LUFS, true peak
2. **Stereometer**: Mid/Side goniometer (stereo width and phase), optionally coloured by frequency band
3. **Oscilloscope**: triggered waveform with pitch lock
4. **Spectrum**: 96-band analyzer with peak hold, plus a press-and-hold pitch readout

The loudness, oscilloscope, stereo and band-splitting DSP is Prism's own native C++
(https://github.com/Boof2015/prism), copied **unmodified**; capture, spectrum, pitch finder and UI are
new and dependency-free.

> This build keeps the `com.meter` package from the previous version, so it installs over it.
> (The very first "Prism Meter" build used a different package and is a separate app.)

## Build and run

1. Open this folder in Android Studio (accept the NDK / CMake 3.22.1 installs and any Android Gradle
   Plugin update it offers).
2. Select the **release** build variant (View, Tool Windows, Build Variants), then Run on the phone.
   For an APK to copy to the phone: Build, Build APK(s). Release is signed with the debug key so it
   installs directly.
3. Open Meter and pick a capture mode on the start screen (below).

## If Android Studio shows no Run button

The Run button only appears after Gradle sync succeeds, so check these in order:

1. **Open the right folder.** Use File, Open and choose the folder that directly contains
   `settings.gradle.kts` (the unzipped `meter` folder). Opening its parent, or a different level, gives a
   project with no Android module and no Run.
2. **Let sync finish.** Watch the Build tab at the bottom. Click the elephant icon ("Sync Project with Gradle
   Files") to retry.
3. **Accept installs.** Sync may ask to install Android SDK Platform 35, NDK and CMake 3.22.1 (SDK Manager,
   SDK Tools tab), and to accept licenses. Until those are installed, sync fails and Run stays missing.
4. **Gradle JDK.** Settings, Build, Execution, Deployment, Build Tools, Gradle: set Gradle JDK to the
   bundled JDK (17 or newer).
5. **Plugin version.** If Studio says the Android Gradle Plugin is too old, use its Upgrade Assistant
   (Tools menu) or edit the version in the root `build.gradle.kts`.
6. After sync, pick the `app` configuration in the toolbar dropdown, select your phone, and press Run.

The Gradle wrapper (`gradlew`, `gradle/wrapper/`) is included, so `./gradlew assembleRelease` also works from
a terminal once the SDK is installed.

## Gestures

| Where | Gesture | Effect |
|---|---|---|
| Anywhere | Swipe left / right | Next / previous analyzer |
| Any page | Tap the FULL / SAFE chip (top right) | Menu: stop capture, or (in SAFE) switch to full capture |
| Loudness | Tap | Reset integrated loudness and held peaks |
| Stereometer | Tap | Toggle **RGB multi-band** colouring <-> single colour |
| Oscilloscope | Tap | Cycle vertical zoom (x1, x2, x4, x8) |
| Spectrum | Tap | Reset peak-hold ticks |
| Spectrum | **Press and hold**, then drag **left / right** | Readout at your finger: the strongest peak within a thumb-width of it, shown as `-7.37 dB \| 43.71 Hz \| F1 + 2 Cents`. It follows your finger across the spectrum (dim line = finger, bright line = the peak it snapped to) |
| Spectrum | Hold, then drag **up / down** | Spectrum **smoothing**: up = smoother (more time averaging), down = less (down to raw, unsmoothed frames). Dragging half the window height covers minimum to maximum. Smoothing returns to normal when you lift your finger |

Long-press no longer stops capture (it is used by the spectrum); use the chip menu or the notification's
Stop button. In very short pop-ups (under ~96 dp tall) the header and chip are hidden; use the notification.

### Stereometer

Mid/Side goniometer: a mono signal is a vertical line, hard-left and hard-right run along the diagonals,
anti-phase is horizontal, and the diamond edge is full scale on one channel. Newest points are brightest.
The diamond is sized to fill the frame with a small margin in any window shape (split screen, pop-up,
landscape), and the trace is clipped to it, so nothing, including filter overshoot above full scale in
RGB mode, can draw outside the diamond. There is no side meter; correlation is a number in the header.
In **RGB multi-band** mode the trace is split at 250 Hz and 2.5 kHz (Prism's crossovers) and drawn red
(low), green (mid), blue (high) with additive blending, so overlaps show as yellow, cyan or white. The header
shows the stereo correlation. Needs full capture (stereo); in recording-safe mode the page says so.

### Pitch readout

Press and hold on the spectrum, then slide your finger: the readout reads the frequency under your finger, not
just the loudest one in the signal. It finds the strongest peak within about 16 dp either side of the finger
(on the log frequency axis), refines it to a fraction of an FFT bin, and shows its level, frequency, and the
nearest note with cents. If nothing is audible there it shows `--`. The box sits on the opposite half of the
window from your finger so it is never covered, and it scales to the window (one line, or two when narrow).

It uses a finer 8192-point FFT, allocated only while you are holding. On synthetic tones it is within about
1.5 cents at 43.7 Hz and under 1 cent above 200 Hz; with two tones present, a finger near the quiet one reads the
quiet one. Real music is less clean and the window is about 170 ms. In recording-safe mode the input is much
coarser, so the readout shows `~` and the note without cents.

### Smoothing

Normal smoothing is the original feel: bars rise instantly and fall at 45 dB/s. While holding on the spectrum,
dragging **up** adds time averaging (up to a 1.5 s time constant) so the bars stop twitching, and dragging
**down** removes the fall-off until every analysis frame is shown raw. Half the window height spans the whole
range, and lifting your finger snaps smoothing back to normal.

## Screen recording: the two capture modes

Android allows **only one screen-capture (MediaProjection) session at a time**; starting a new one ends
the previous one. Full capture needs a session, so it cannot coexist with a screen recorder that also
uses one. Meter therefore has two modes:

- **Full capture**: exact loudness (ITU-R BS.1770 LUFS), true peak, 48 kHz stereo oscilloscope, spectrum and
  stereometer. Starting it ends any screen recording or cast that is already running.
- **Recording-safe**: reads the system output mix through Android's `Visualizer` effect, which needs no
  screen-capture session, so it keeps running alongside a screen recording. The trade-off is quality:
  8-bit mono snapshots, so there is **no LUFS, true peak or stereometer**. You get RMS/peak level (dBFS),
  a shorter oscilloscope window (~16 ms), and a coarser spectrum (noise floor around -48 dBFS).

### Stereometer while screen recording

The Stereometer needs separate left and right channels, which only Full capture provides; the recording-safe
source is a mono mix, so no stereo picture can be built from it. Because Android allows one screen-capture session
at a time, another app's screen recorder and Meter's Full capture can't both run, so the Stereometer page shows
why instead of a picture while a recording has taken over. The options are: (1) keep recording with something that
doesn't use Android's screen-capture API (for example scrcpy from a computer, as far as I know), (2) use the
Loudness, Oscilloscope and Spectrum pages, which all work in recording-safe mode, or (3) have Meter do the
recording itself, since one capture session can supply both audio and video. Option 3 is not built yet.

If Android ends a Full session (for example because a screen recording starts), Meter **switches to
recording-safe by itself** instead of going dark; the chip shows `SAFE !`. It never restarts Full on its own,
because that would stop your recording. Use the chip menu to go back to Full when you are done recording.

## Memory design

- Zero dependencies: no AndroidX, Compose or Material. One Activity, one custom View, one Service.
- The native engine (~3.7 MB) exists only while a session runs and is freed on stop; the native library isn't
  loaded until the first session.
- Stereometer buffers (~370 KB native, ~48 KB Java) are allocated only the first time that page is opened.
  The fine pitch FFT (~300 KB) exists only while you hold on the spectrum.
- No steady-state allocation: preallocated buffers, Paints, Path and StringBuilders; text is drawn straight
  from StringBuilders.
- Only the visible analyzer's expensive work runs (scope trigger, FFT, stereo splitting); loudness is always
  integrated.
- Rendering stops when the window isn't visible; idle polling is 4 Hz; active drawing is capped at 60 fps.
- arm64-v8a only, `c++_static`, R8 shrinking, 16 KB page alignment.
- Measure on device: `adb shell dumpsys meminfo com.meter` (TOTAL PSS), with capture running.

## Limits

- Android only exposes audio that the playing app allows to be captured. Apps or content that opt out
  (some streaming/DRM apps, calls) show silence in Full capture.
- Recording-safe depends on the device letting an app attach to the output mix. Android documents this,
  but it has not been verified on a Galaxy S25+. If the start screen reports it isn't available, or the
  level stays at -inf while audio plays, that is the cause.
- The oscilloscope shows Prism's display-shaped waveform: above a few hundred Hz it reads roughly 3 dB low
  by design. Use the loudness page for calibrated levels.
- Android also ends a screen-capture session when the screen locks.

## Tests

`tests/run.sh` (needs g++) checks the DSP on a desktop: a -23 dBFS 1 kHz stereo sine reads -22.99 LUFS; a
-6 dBFS single-channel tone reads -6.02 dBTP; the scope trigger is steady; the spectrum reads within 1.5 dB;
the pitch finder is within a few cents and a fraction of a dB. `tests/e2e.kts` drives the real Kotlin
`NativeMeter` bridge through JNI on a desktop JVM: full and safe modes, switching, pitch overlay, stereometer
geometry (mono / left-only / anti-phase), band isolation and the finger-window pitch reads (29 checks).
`tests/smoothing.kts` checks the spectrum smoothing curve (normal = original ballistics, minimum = raw, maximum =
~1.5 s averaging).

## License

GPL-3.0, inherited from Prism (see `LICENSE`). If you distribute the app, you must offer the source.
