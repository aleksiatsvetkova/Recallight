# Recallight

**Shine a light on what you've learned.**

Recallight is an offline Android study notebook. Organize your studies by Program, Curriculum Year, Standing Grade / Year, and Subject / Course, write notes, mark the key terms as you go, and turn them into quick A–D quizzes in one tap. Every answer feeds a review schedule, so the questions you miss come back sooner and the ones you know wait longer. Everything you study works without internet, and your notes stay on your phone unless you choose to share them.

## Install Recallight

Open the [GitHub releases page](https://github.com/aleksiatsvetkova/Recallight/releases), choose the newest release, and download its APK from **Assets**. Open the downloaded file and follow Android's installation prompts. If asked, allow the app opening the APK to install apps from that source; you can revoke that permission afterward.

- **Requirements:** Android 11 or later.
- **Note:** Recallight is still in early development. Features may be incomplete, and bugs or unexpected behavior may occur.

## Study smarter with your own notes

- **Programs and Standing:** Set up your Program (for example BSIT), its Curriculum Year (for example 2024–2025), and your Standing Grade / Year (for example Year 2 or Grade 12). Mark one Standing as current, and switch between Standings from Home.
- **Subject / Course cards:** Each Subject / Course has a card with an optional code, a title, a color theme and pattern, and an optional photo. Drag cards to reorder them, move them to another Standing, and archive the ones you've finished.
- **Topics:** Group the notes and quizzes in a Subject / Course by topic, such as a week or a unit, and drag items between topics. Deleting a topic never deletes your notes.
- **Notes by Subject / Course:** Pin important notes and sort by date, title, or your own order.
- **A notebook that saves itself:** Notes save as you type. Format text with bold, italics, lists, and code. Each note shows when it was created and last edited.
- **Photos, PDFs, and recordings:** Attach photos and PDFs to a note and read PDFs right in the app. Record audio clips from the note editor; recording keeps going with the screen off.
- **Dictation:** On phones with offline speech recognition, dictate straight into your note. Your speech is processed on the phone and works in airplane mode.
- **Key terms:** Mark the important words in a note and add a definition. Select a word in your note to fill in the term.
- **Quizzes from your key terms:** Recallight turns the key terms in a Subject / Course into A–D questions. Check every question before saving: edit it, swap it for another, or remove it. You can also write your own questions.
- **Learn from mistakes:** After a quiz, see your score and the questions you missed, with the right answers. A missed question links back to the note it came from, and you can retry just the ones you got wrong.
- **Spaced review:** Each question has its own schedule. Home tells you when questions are ready to review and what to do next.
- **Search:** Find any note by a word in its title or text, with matches highlighted, and narrow results by Subject / Course, Standing Grade / Year, or date.
- **Share without an account:** Share a Subject / Course, or a whole Standing, as a `.recallight` file, or show a small QR code with the Subject / Course list. Friends open the file or scan the code to import it. Your attempts, review schedule, and progress are never included.
- **Make it yours:** Light, dark, or automatic theme, with the option to use your wallpaper colors. Choose whether quizzes show feedback after each answer or only at the end.

### See how bright your knowledge shines

The Progress tab shows a mastery level for each Subject / Course in your Standing: how many of its questions you got right last time and are up to date on. It's not a grade, just a guide to where a review helps most.

| Level | Mastery |
| --- | --- |
| **Flicker** | Under 25% |
| **Glow** | 25–49% |
| **Bright** | 50–79% |
| **Radiant** | 80% and up |

Each Subject / Course also shows how many of its questions you've tried, your right answers in the last 30 days, and how many are late for review.

## Start studying

1. Open Recallight and tap **Get started**. Enter your Program, its Curriculum Year, and your Standing, then add your first Subject / Course.
2. On Home, tap **New note**, choose the Subject / Course, and start writing.
3. Add at least two key terms in that Subject / Course, each with a definition. Select a word in your note and tap **Add key term** to fill it in. Quizzes use other key terms from the same Subject / Course as wrong answers; if there aren't enough, you can type the missing options yourself.
4. Tap **Make quiz**. Check the questions, edit or swap any you don't like, and tap **Save quiz**.
5. Tap **Take quiz**. When you finish, open a missed question's source note to read it again.
6. Come back when Home says questions are ready to review and tap **Start review**.

## Keep your notes safe

Your notes exist only on this phone unless you share or back them up. Recallight has no cloud copy, and Android's automatic backup is turned off for it. **Uninstalling the app or clearing its storage deletes everything.**

- Open **Settings → Backup → Back up now** to save a backup file with all your Programs, Subjects / Courses, notes, attachments, quizzes, and review history. Keep it somewhere private: it contains your personal notes.
- To move to a new phone, or after reinstalling, choose **Restore a backup** and pick the file. Recallight checks the whole file first; if anything is wrong, your current data stays as it was.

## Keep Recallight up to date

Recallight checks GitHub once each time the app starts. You can also open **Settings → About → Check for updates**.

When an update is available, review its release notes and choose **Install**. If Android asks, allow Recallight to install apps from this source; you can revoke that permission afterward. Recallight then downloads and verifies the update and opens Android's installer, where you confirm it.

An update keeps all your notes, quizzes, and settings. If verification fails or the update is signed by someone else, it will not be installed; don't uninstall the app to get around that warning, because uninstalling deletes your notes. Everything except the update check and the first use of the camera scanner works offline.

## Privacy and offline use

- There is no account, analytics, or ads. Your notes, quizzes, attachments, and recordings stay on your device and are never uploaded.
- Dictation uses only your phone's on-device speech recognizer. Recordings and speech stay on the phone.
- Update checks contact GitHub each time the app starts. Downloading an update also uses GitHub's servers, and only after you choose **Install**. GitHub receives connection information such as your IP address.
- Sharing happens only when you tap **Share**, **Save to device**, or **Show QR code**. A shared file passes to the app you choose, such as Quick Share, and that app's privacy practices apply. Quick Share can send to a nearby phone without internet. A file contains notes, quizzes, and (if you leave it on) attachments for what you shared. A QR code contains only your Program, Curriculum Year, Standing, and the Subject / Course names and topics.
- Scanning a QR code with the camera uses Google's code scanner from Google Play services, which downloads once the first time you scan. Recallight needs no camera permission and sends nothing. If it isn't available, choose **Scan from a photo or screenshot**, which works offline.
- Backups leave the device only when you save or share them somewhere. Sharing a file passes it to the app you choose, and that app's privacy practices apply.

## Feedback

Use this repository's [Issues](https://github.com/aleksiatsvetkova/Recallight/issues) tab to report a bug or suggest a feature. For bugs, include your Android version, Recallight version, steps to reproduce, and what you expected versus what happened.

Issues are public. Do not include your notes, recordings, backups, or other personal information. Use a made-up example if you need one to explain a problem.

## Ownership and permitted use

© 2026 aleksiatsvetkova. All rights reserved.

Recallight is proprietary, not open-source software. Ordinary app use is permitted, including writing notes, making quizzes, and exporting or restoring your backups. Modification of the app is reserved to aleksiatsvetkova; no general permission for redistribution, reverse engineering, or unpermitted AI or automated extraction is granted. Applicable mandatory legal rights remain unaffected.

You keep your rights in your own notes, files, and recordings. Bundled fonts are licensed under the SIL Open Font License; applicable third-party licenses remain in effect.

See [Copyright & Ownership Notice](COPYRIGHT.md) and [Restricted Use Policy](POLICY.md) for the full terms. This README is an end-user overview, not a separate license grant.
