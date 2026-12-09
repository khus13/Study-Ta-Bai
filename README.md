# Study Ta Bai

Study Ta Bai is an AI-supported, gamified supplemental learning and teaching platform, built as a Java desktop application for the classroom. Teachers **build quizzes and flashcards from their lessons**, **run live or self-paced sessions**, and **track class and student performance**, while students **join with a code and a nickname, with no account needed**.

## Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | Java Swing | Builds the desktop user interface. |
|          | Java2D | Paints the animated Filipino-province scenery (no image files or extra UI libraries). |
|          | Crimson Text, Fira Sans (SIL OFL fonts) | Typography, bundled in `resources/fonts`. |
| **Backend** | Java 17+ | Application logic, sessions, scoring and reports. |
|          | `ServerSocket` / `ObjectOutputStream` | Live play over the local network. The teacher's app is the game server. |
|          | PBKDF2 (`PasswordHasher`) | Teacher password hashing. |
| **Storage** | Java serialization (`DataStore<T>`) | Saves data as `.ser` files in `data/` (atomic write). No database server needed. |
|          | `SafeDeserializer` | Allow-list, depth and size limits on every file read. |
| **Document Parsing** | JDK (TXT, DOCX) | Extracts lesson text. |
|          | Apache PDFBox 3.0.3 | Extracts text from PDF lessons (optional). |
| **Tools** | Maven 3 (optional) | Build and run with `mvn compile exec:java`. |
|          | `run.sh` / `run.bat` | Build and run with only a JDK. |
|          | IntelliJ IDEA / NetBeans / Eclipse | Optional IDEs. |
|          | `test.sh` | Runs the automated tests (no test framework needed). |
|          | Git and GitHub | Version control |

## Features

### 1. Teacher Accounts and Authentication
- Teacher registration, login and logout.
- PBKDF2 password hashing with a 5-attempt lockout (1 minute).
- Students never need an account: they join with a join code and a nickname.

### 2. Lessons
- Upload TXT, DOCX or PDF lessons, then view and edit the extracted text.
- Uploaded files are not kept, only their extracted text.
- Files are checked by content, so an `.exe` renamed to `.pdf` is rejected.

### 3. Quizzes and Flashcards
- Build quizzes by hand with Multiple Choice (2 to 6 options), True/False and Short Answer questions.
- Reorder questions and set timers, points, images and standard codes.
- Create flashcard sets that can be assigned as homework.
- AI-assisted generation from lessons (planned, see [Known Limitations](#known-limitations)).

### 4. Sessions
- **Live game:** lobby, question flow, leaderboard, emoji reactions with fun captions, optional background music, and start / pause / resume / skip / end controls.
- **Self-paced:** assign an activity with a due date. Answers after the due date are refused.
- Speed or practice scoring, instant feedback.
- Students join with host, port, join code and nickname. Optional local "save my progress" history.

### 5. Reports
- Class report: average score, completion, hardest questions and mastery by standard.
- Student report: per-question results, time and progress over time.
- Export to CSV (injection-safe) and PDF.

### 6. Accessibility and Accommodations
- Read-aloud (text-to-speech), extended timers, high-contrast mode and adjustable font size.
- Full keyboard play (1-6, Enter, Space, arrow keys).
- Teachers can apply accommodations per session or per student.

### 7. Security
- Server-side scoring and timing, input validation, and rate limits on joins and reactions.
- Safe deserialization of all saved data.
- Students send only a nickname (privacy by design).

## User Interface

| Website UI Screenshots |
| :---: |
| **Role Select (I'm a teacher / I'm a student)** |
| *(add screenshot)* |
| **Teacher Login / Sign Up** |
| *(add screenshot)* |
| **Lessons** |
| *(add screenshot)* |
| **Quizzes & Flashcards** |
| *(add screenshot)* |
| **Quiz Editor** |
| *(add screenshot)* |
| **Run a Session (Host)** |
| *(add screenshot)* |
| **Live Leaderboard** |
| *(add screenshot)* |
| **Student Join Screen** |
| *(add screenshot)* |
| **Student Question Screen** |
| *(add screenshot)* |
| **Flashcards** |
| *(add screenshot)* |
| **Reports** |
| *(add screenshot)* |

## Folder Structure

```
Study-Ta-Bai/                                  # Repository root
├── README.md                                  # Project overview, setup guide and reference
├── .gitignore
├── samplequiz.txt                             # Sample quiz text file for the console prototype
├── WayGround.java                             # Early console prototype (OOP quiz game)
├── Quiz.java, Question.java                   # Prototype classes
├── MultipleChoiceQuestion.java, TrueFalseQuestion.java, IdentificationQuestion.java
├── FileManager.java                           # Prototype save/load and text import/export
└── studytabai-java/                           # The main desktop application
    ├── pom.xml                                # Maven build (Java 17, PDFBox)
    ├── run.sh, run.bat                        # Build and run without Maven
    ├── test.sh                                # Compile and run all tests
    ├── Instructions.md                        # Step-by-step setup guide
    ├── README.md                              # Architecture and design notes
    ├── data/                                  # Serialized files, created at runtime
    ├── lib/                                   # Optional: PDFBox jars for non-Maven runs
    └── src/
        ├── main/
        │   ├── resources/fonts/               # Crimson Text and Fira Sans (OFL)
        │   └── java/ph/studytabai/
        │       ├── Main.java, AppContext.java # Entry point and shared services
        │       ├── model/                     # User, Teacher, Question types, Quiz, FlashcardSet, Participant, Accommodation...
        │       ├── session/                   # Session, LiveSession, SelfPacedSession, scoring strategies
        │       ├── storage/                   # DataStore, SafeDeserializer
        │       ├── net/                       # GameServer, GameClient, Messages
        │       ├── service/                   # AuthService, PasswordHasher, DocumentParser, TextToSpeech, MusicPlayer, MemeBank, StandardsSeed
        │       ├── report/                    # ReportService, CsvExporter, PdfExporter, SimplePdf, Table
        │       ├── util/                      # Json
        │       └── ui/                        # MainFrame, TeacherHome, panels, dialogs, theme and painted artwork
        └── test/java/ph/studytabai/           # ModelTests, LogicTests, ui/UiSmokeTest
```

## Accounts

There are no pre-made accounts.

| Role | How to get in |
|------|---------------|
| Teacher | Click **I'm a teacher → Create account** (name, email, password of 8+ characters). |
| Student | Click **I'm a student**, then enter the host, port, join code and a nickname. |

## 1. Setup and Installation

### Setup with an IDE or Maven (Development)

**Prerequisites:** JDK 17 or higher (a JRE is not enough; `javac -version` must work) · Maven (optional) · an IDE such as IntelliJ IDEA, NetBeans or Eclipse (optional).

1. **Check Java.**

   ```bash
   java -version
   javac -version
   ```

   Both should say 17 or higher.

2. **Get the project.**

   ```bash
   git clone https://github.com/<your-username>/Study-Ta-Bai.git
   cd Study-Ta-Bai/studytabai-java
   ```

3. **Run it** using one of these:

   - **IntelliJ IDEA:** *File → Open* the `studytabai-java` folder (the one with `pom.xml`), let Maven import, then run `src/main/java/ph/studytabai/Main.java`.
   - **NetBeans:** *File → Open Project*, right-click the project → *Run* (main class `ph.studytabai.Main`).
   - **Eclipse:** *File → Import → Maven → Existing Maven Projects*, then *Run As → Java Application* on `Main.java`.
   - **Maven (terminal):**

     ```bash
     mvn compile exec:java
     ```

4. The **Study Ta Bai** window opens with two buttons: **I'm a teacher** and **I'm a student**.

5. **Try it on one computer:**
   1. Sign up as a teacher.
   2. **Lessons** tab → upload a lesson.
   3. **Quizzes & Flashcards** tab → create a quiz.
   4. **Run a Session** tab → choose the quiz, keep *Live game*, click **Host session**. Note the host, port and join code.
   5. Start a second copy of the app, click **I'm a student**, and join with host `127.0.0.1`, the port (default `5050`), the code and a nickname.
   6. Press **Start** in the teacher window and answer in the student window.
   7. **Reports** tab → view results and export CSV or PDF.

---

## 2. Run without Maven or an IDE

**Linux / macOS:**

```bash
cd studytabai-java
./run.sh          # if "permission denied": chmod +x run.sh
```

**Windows:** double-click `run.bat`, or in Command Prompt:

```bat
cd studytabai-java
run.bat
```

These scripts compile `src/main` into `out/` and start `ph.studytabai.Main`.

### PDF lessons without Maven

TXT and DOCX work out of the box. For PDFs, download `pdfbox-3.0.x.jar` and its dependencies (`fontbox`, `pdfbox-io`, `commons-logging`) from Maven Central and place them in `studytabai-java/lib/`.

## Using it in a real classroom

- The teacher's computer and the students' computers must be on the **same Wi-Fi or network**.
- The teacher shares their computer's address (for example `192.168.1.20`), the port and the join code.
- If students cannot connect, allow Java through the teacher's firewall for that port, or choose another port in the *Network port* box.
- Live play is not encrypted. Use a trusted classroom network.

## Configuration reference

| Setting | Meaning | Default |
|---------|---------|---------|
| `-Dstb.data=/path/to/folder` | Folder where `.ser` data files are saved | `data/` next to the app |
| Network port (in the Run a Session screen) | Port the teacher's game server listens on | `5050` |
| `ANTHROPIC_API_KEY` | API key for AI features (environment variable, never stored in code or data files). Only needed once AI features are available. | *(not set)* |
| `ANTHROPIC_MODEL` | Optional model override for AI features | *(app default)* |

Back up the `data/` folder to keep accounts, lessons, quizzes and sessions.

## Network overview

Live play does not use a web API. The teacher's app hosts a `ServerSocket`, and students connect with the Swing app. Messages are serialized `Messages.*` objects.

| Direction | Message | Purpose |
|-----------|---------|---------|
| Student → Teacher | `JoinRequest` · `AnswerSubmit` · `ReactionMsg` · `Leave` | Join with code and nickname, submit answers, send emoji reactions, leave |
| Teacher → Student | `JoinResponse` · `StateUpdate` · `AnswerResult` · `ReactionBroadcast` · `ErrorMsg` | Join result, game state and leaderboard, answer feedback, reactions, errors |

## Object-oriented design

| Pillar | Where |
|--------|-------|
| Abstraction | `Question`, `Activity`, `User`, `Session` (abstract); `Exporter`, `Reportable`, `ScoringStrategy` (interfaces) |
| Inheritance | `MultipleChoiceQuestion` / `TrueFalseQuestion` / `ShortAnswerQuestion` extend `Question`; `Quiz` and `FlashcardSet` extend `Activity`; `LiveSession` and `SelfPacedSession` extend `Session`; `Teacher` extends `User` |
| Polymorphism | `isCorrect()`, `toStudentView()`, `canAnswer()`, `effectiveTimeMs()`, `Exporter.export()`, `ScoringStrategy.points()` |
| Encapsulation | Private fields, validating setters, read-only list views, immutable DTOs (`Answer`, `Option`, `QuestionView`, messages) |

## Security measures

PBKDF2-HMAC-SHA256 password hashing with random salt · lockout after 5 failed logins (1 minute) · input validation on the teacher side · server-side scoring and timing so students cannot cheat from the client · rate limits on joins and reactions · allow-listed deserialization with depth and size limits · uploads checked by real content, not file name · CSV export protected against formula injection · students identified only by nickname and a hashed rejoin token · uploaded files are not stored, only extracted text.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `javac: command not found` | Install a JDK (not just a JRE) and reopen the terminal |
| "release version 17 not supported" | Your Java is older than 17. Install JDK 17+ and select it in your IDE |
| Window text is tiny or huge | *View* menu → Larger text / Smaller text / Reset (or Ctrl + / Ctrl -) |
| PDF upload says it needs PDFBox | Use Maven, or put the PDFBox jars in `lib/` |
| Students get "Could not connect" | Check host, port, firewall, and that the session is still hosted |
| "That nickname is taken" | Nicknames must be unique in a session; pick another |
| App fails to start with a data error | `.ser` files may be from another version. Move `data/` aside to start fresh |
| No sound from read-aloud (Linux) | Install `espeak-ng` (or `espeak` / `spd-say`) |

## Known Limitations

- **AI features are not implemented yet.** The project goal and `Instructions.md` describe an AI study assistant, but the current source code contains no AI integration. Quizzes are written by hand.
- Live play is LAN-only, with no internet relay and no TLS.
- `.ser` files are tied to the class definitions. If a model class changes, old data may not load.
- A full screen-reader audit has not been done (Swing has no live-region announcements).
- Question images should be small PNG/JPG/GIF files (up to about 1 MB).
- Scanned (image-only) PDFs are not supported.
- The built-in standard codes are placeholder samples. Type your own in the question editor.

## Future Updates

- AI quiz and flashcard generation from lessons
- Internet relay or QR-code join link, and TLS for sockets
- OCR for scanned PDFs; import/export of quizzes
- Team mode and more game modes through new `ScoringStrategy` classes
- Auto-advance when everyone has answered; per-question result charts
- Screen-reader announcements; UI localisation

## Credits

Created by:

| Member Name | Role | Github |
|-------------|------|--------|
| Khugo Sebastian E. Auditor | UI/UX Designer and CI/CD Manager | <https://github.com/khus13> |
| Enoch T. Matugas | API Integration & Testing | <https://github.com/Herondonor> |
| Andrea Keisha L. To Chip | Project Manager & Database Architect | <https://github.com/ShadowZarina> |
