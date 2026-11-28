# Voice_EXApp

Native Android voice-practice app built with Kotlin, Jetpack Compose, Android SpeechRecognizer, and Text-to-Speech.

## Build

Open the project in Android Studio or build a debug APK with JDK 21 and Android SDK Platform 35:

```sh
./gradlew :app:assembleDebug
```

The generated APK is at `app/build/outputs/apk/debug/app-debug.apk`. Download the latest APK from the [latest release](https://github.com/Vladimir-1971/Voice_EXApp/releases/latest/download/Voice_EXApp-debug.apk), or browse all versions on the [Releases page](https://github.com/Vladimir-1971/Voice_EXApp/releases).

Allow microphone access when prompted. Online speech recognition may require an internet connection. To require local processing, enable **Offline recognition** under **Settings**; this uses Android's on-device recognizer and is available only on Android 13 or later when a speech pack is installed for the selected study-language locale. The app checks installed on-device languages and does not fall back to online recognition in this mode. Text-to-speech voices may also require downloaded voice packs for offline use.

The **Dictionary** screen mirrors the folders and files in `app/src/main/assets` (currently five files). At startup, the app rebuilds the hierarchy and reloads each text dictionary from its asset file into SQLite, linking each question to its source file. Select individual files or folders to control which questions are included in practice; files from only one language folder can be selected at a time. A folder checkbox shows a partial state when only some descendants are selected. The selection is saved on the device. Tap a language folder to choose its speech voice and recognition locale; tap a file name to open that file's questions in a separate editor window. Local edits are associated with that asset file and are replaced by the asset contents the next time the app starts. See the [ER database schema](docs/database-schema-ER.png) and the [SQL schema](docs/database-schema.sql).

Open the hamburger menu and choose **History** to review completed practice sessions. The table shows session date, start/end time, duration, correctly answered questions, first-try and retry counts, and the first-try percentage of correct answers. Tap either answer count to see the questions, their IDs, CEFR levels, and number of hints. Skipped and unanswered questions do not count as correct. Questions and session results are stored in the local SQLite database. The EN word assets use one Russian word, its English translation, and its CEFR level per `|`-separated line; EN phrase assets use the Russian phrase and English translation. DE files use the Russian prompt followed by the German translation (and a CEFR level for words).

### German dictionary source

The German entries in `app/src/main/assets/dictionary/DE/DE_phrases.txt` and `DE_words.txt` are taken from Carl Friedrich Splittegarb, *Deutsches Lesebuch für die ersten Anfänger* (1784), pp. 1–4. The [Internet Archive scan and catalog record](https://archive.org/details/477674860) identifies the author, title, year, and a Public Domain Mark 1.0 license. German source sentences are transcribed from the book; the Russian prompts are translated from those German sentences. The transcription normalizes long-s (`ſ`), historical spelling, and umlaut typesetting for readable Unicode without inventing source sentences.

### Voice commands

Say these commands in English (the selected English recognition locale is used):

- **Switch practice list:** “Start Phrases” or “Start Words”.
- **Repeat the current question:** “Repeat question” or “Repeat”.
- **Move to the next question:** “Skip question” or “Skip”.
- **Go back one question:** “Previous question” or “Go back one question”.
- **Go back several questions:** “Go back three questions”, “Previous two questions”, or use a number, for example “Go back 4 questions”. The position stops at the first question if the requested number goes past the beginning.
- **Return to the beginning:** “First question” or “Start from the beginning”.
- **Hear your first-try rating:** “Rating”. The app reports how many unique questions you have answered and the percentage answered correctly on the first attempt. The rating is kept only for the current app session and resets when you restart the app, change the question list, or clear it.
- **Clear your first-try rating:** “Clear rating”. This resets the current statistics so a new rating starts from zero.

During practice, use **Turn mic off/on** to stop or restart recognition without pausing the practice session or changing the current question. Re-enabling the microphone resumes listening for that question.

Open the hamburger menu and choose **Settings** to import or edit the practice list and configure the primary-language (Russian) speech voice and recognizer. Each study-language folder has its own speech voice and recognition locale. Recognition settings are saved on the device; language support depends on the installed Android recognition service and speech packs. **Segmented recognition** requests speech results in segments when supported by the recognition service; turn it off to use a single complete result instead. This setting is saved on the device and is enabled by default. Voice and recognition-language selections are preserved across app restarts. Choose **Commands** from the hamburger menu to browse command groups and their synonyms by dictionary language. During practice, the recognizer uses the selected study-language locale and recognizes commands in that study language. If speech is not recognized or the service times out, the app automatically restarts listening until you stop the practice. If offline recognition does not start, it reports a timeout instead of silently switching to online recognition.

Under **Settings → Answer checking**, choose a delay from 0 to 5 seconds in 0.5-second steps before the app evaluates a recognized translation. The selected delay is saved on the device. To accept equivalent translations, add them as additional `|`-separated fields on the same phrase-list line after the primary English translation.
