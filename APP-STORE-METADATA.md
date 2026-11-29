# App Store Connect metadata (v1.0)

Paste-ready text for the App Store Connect fields. Each block is checked
against Apple's character limit (the limit is in the heading).

Decisions to confirm are marked **DECIDE**.

---

## English (primary language)

### Name (30)
```
SussMeter : Truth Detector
```

### Subtitle (30)
```
Who's sus? Play with friends
```

### Promotional text (170)
```
Ask a question, hold the screen, and watch the sus meter swing from TRUTH to LIAR. Play with friends in the same room. No account, no internet needed.
```

### Description (4000)
```
One player answers out loud. Everyone watches the sus meter.

SussMeter is a face-to-face party game for friends in the same room. Someone asks a question, someone answers it, and the meter decides: TRUTH, HMM, or LIAR.

HOW IT WORKS
• Calibrate once with a fingertip on the rear camera, so the game knows what "normal" looks like for you.
• Hold the screen to ask. Your friend holds the screen to answer.
• The sus meter reads four things: your pulse through the camera, how fast you start answering, how fast you talk, and how much you hesitate. On iPhones with Apple Intelligence it also reads how the answer is phrased.
• You get a score and a one-line verdict that everybody can argue about.

PLAY TOGETHER, NO SETUP
• Create a room, share the 4-digit code, and everyone joins from their own iPhone.
• Phones connect directly when they are nearby. No account, no sign-in, no internet needed.
• Or try it on a single phone.

PRIVATE BY DESIGN
• Your voice, pulse and photos never leave your iPhone.
• No account, no ads, no tracking.

FOR ENTERTAINMENT ONLY
SussMeter is a game. It is not a lie detector or a medical device, and its score says nothing true about anyone. Questions and answers are spoken in English.

Requires an iPhone with iOS 18 or later.
```

### Keywords (100)
```
truth or lie,party,friends,liar,sus,quiz,game night,pulse,group,icebreaker,questions,face to face
```

---

## Indonesian (add as a second localization)

### Name (30)
```
SussMeter : Truth Detector
```

### Subtitle (30)
```
Siapa yang sus? Main bareng
```

### Promotional text (170)
```
Ajukan pertanyaan, tahan layar, dan lihat sus meter bergeser dari TRUTH ke LIAR. Main bareng teman di ruangan yang sama. Tanpa akun, tanpa internet.
```

### Description (4000)
```
Satu pemain menjawab dengan lantang. Semua orang menonton sus meter.

SussMeter adalah game pesta tatap muka untuk teman-teman di ruangan yang sama. Satu orang bertanya, satu orang menjawab, dan meter yang memutuskan: TRUTH, HMM, atau LIAR.

CARA KERJANYA
• Kalibrasi sekali dengan menempelkan ujung jari di kamera belakang, supaya game tahu kondisi "normal" kamu.
• Tahan layar untuk bertanya. Temanmu menahan layar untuk menjawab.
• Sus meter membaca empat hal: denyut nadimu lewat kamera, secepat apa kamu mulai menjawab, secepat apa kamu bicara, dan seberapa sering kamu ragu. Di iPhone dengan Apple Intelligence, ia juga membaca cara jawabanmu disusun.
• Kamu mendapat skor dan satu kalimat vonis untuk diperdebatkan bareng.

MAIN BARENG, TANPA REPOT
• Buat ruangan, bagikan kode 4 digit, dan semua orang bergabung dari iPhone masing-masing.
• Ponsel terhubung langsung saat berdekatan. Tanpa akun, tanpa login, tanpa internet.
• Atau coba di satu ponsel saja.

PRIVAT SEJAK AWAL
• Suara, denyut nadi, dan fotomu tidak pernah keluar dari iPhone.
• Tanpa akun, tanpa iklan, tanpa pelacakan.

HANYA UNTUK HIBURAN
SussMeter adalah game. Ini bukan alat pendeteksi kebohongan atau alat medis, dan skornya tidak menyatakan hal yang benar tentang siapa pun. Pertanyaan dan jawaban diucapkan dalam bahasa Inggris.

Membutuhkan iPhone dengan iOS 18 atau lebih baru.
```

### Keywords (100)
```
jujur atau bohong,pesta,teman,bohong,sus,kuis,game seru,denyut nadi,kelompok,ice breaker,tebak
```

---

## Fields that are not translated

| Field | Value |
|-------|-------|
| Support URL | `https://sussmeter.pages.dev/support` |
| Privacy Policy URL | `https://sussmeter.pages.dev/privacy` |
| Marketing URL | leave empty (optional) |
| Copyright | `© 2026 Pafras` |
| Price | Free (**DECIDE** if you want it paid) |
| Version | 1.0 |
| Primary category | **DECIDE**: Games with subgenres Casual + Trivia, or Entertainment |
| App Privacy | Data Not Collected |
| Export compliance | already answered in the build (`ITSAppUsesNonExemptEncryption = NO`) |

## Choices worth a second look

- **The name is "SussMeter : Truth Detector" (decided).** The word
  "Detector" is the one thing a reviewer could read as a real accuracy claim,
  so everything else in the listing says the opposite: the description ends
  with the entertainment-only disclaimer, the keywords avoid "lie detector",
  and the review notes call the name playful branding. If App Review pushes
  back on the name, the fallback is "SussMeter: Truth or Lie".
- **Age rating questionnaire.** Answer it honestly. Players type a name and
  take a photo, and the asker's spoken question is transcribed and sent to the
  others in the room. If the form asks about user-generated content or
  communication, that is the item to think about; everything else is "None".
- **App Review contact.** App Store Connect also asks for a phone number in
  App Review Information. Notes text is in `APP-REVIEW-NOTES.md`.
- **Indonesian listing vs. English speech.** The Indonesian text tells players
  that questions and answers are spoken in English, matching the app.

## Screenshots (iPhone 6.9", no iPad needed)

Already designed in Figma (section "SCREENSHOTS App Final · 1320×2868"),
all five frames exactly 1320 x 2868, which is a valid 6.9" size:

1. Home: "LIAR-LIAR PANTS ON FIRE"
2. Profile: "SNAP YOUR BEST SUS FACE"
3. Lobby: "PLAY WITH WHOEVER'S SUSS"
4. Measuring: "RACING HEARTBEAT?"
5. Result: "GET THE TRUTH OUTTT"

Upload these. The 1206 x 2622 set ("APP STORE UPLOAD", 6.3") is optional:
App Store Connect scales the 6.9" set down for smaller phones.

Checked in Figma: no caption makes a lie-detector or medical claim. Only the
text layers were checked, not the app UI inside the phone mockups. The
captions are English only, which is fine for both localizations.
