# Play-and-exit mode with a score file and live JSON-lines events

## Problem [feature-002]

This fork's Performous is going to be launched by an outside program (a
"wrapper") that has already chosen which songs to play. The wrapper needs
Performous to play those songs, one after another, and then exit. It also
needs to know how each player did. Performous is a minigame inside the
wrapper here: it does not keep high scores and it should not wait for anyone
to pick things in menus.

Upstream Performous cannot do this today:

- Song folders given on the command line (the positional `songdir`
  arguments in `game/main.cc`) only replace the `paths/songs` setting in
  memory, through `confOverride`. Performous still opens the intro screen and
  the song browser, and someone has to pick a song by hand.
- `writeConfig(gm)` at the end of `mainLoop` can save that replaced
  `paths/songs` into the user's `config.xml`, so a one-off launch changes the
  user's song folders for good.
- After a song, `ScreenSing::activateNextScreen` goes to the hiscore
  name-entry screen ("Players") or to the "Playlist" screen, and both wait
  for input. `Database` saves `database.xml` in `~Database` and in
  `ScreenPlayers::exit`.
- A song with more than one vocal track opens a duet menu in
  `ScreenSing::prepareVoicesMenu`, which waits for Start (or for a 10-second
  timeout through `m_DuetTimeout`).
- Score data is never written anywhere a program can read it, and
  Performous discards it in several places before the song ends:
  `ScreenSing::instrumentLayout` erases instruments whose `dead()` is true,
  the `ScoreWindow` constructor erases singers with a score under 500 and
  instruments with a score under 100, and `ScreenSing::exit` destroys
  `m_engine` and `m_instruments`.
- Startup does work that a single launch does not need: the `Songs`
  constructor always calls `reload()`, which scans every song folder on a
  background thread and rewrites the `songs.json` cache; `Backgrounds` scans
  its folders; `WebServer` starts unless `game/webserver_access` is 0.

## Fix

Add a play-and-exit mode, turned on by a new `--play` flag, plus two output
flags, `--score-out` and `--events`. When `--play` is not given, Performous
must behave exactly as it does today; none of the changes below may affect
the normal game.

Line numbers below are for upstream commit `cde58ef` and are only hints;
find code by the function and class names.

Put the new logic in new files (for example `game/playmode.hh` and
`game/playmode.cc`; `game/CMakeLists.txt` picks up new `game/*.cc` files by
glob) and keep the edits to existing files small. Keep the pure parts
(resolving song arguments, choosing line-rating buckets, building the JSON
documents, formatting one event line) free of SDL and OpenGL so that unit
tests in `testing/` can link them.

### Command line

Add these options in `main()` in `game/main.cc`, in the "Generic options"
group so that `--help` lists them:

- `--play` (a switch, no value). The positional arguments become the ordered
  list of songs to play, instead of song folders that replace `paths/songs`.
  In play mode, do not call `confOverride(songdirs, "paths/songs")`.
- `--score-out <path>`: write the score file (described below) to `<path>`.
- `--events <path>`: write live events (described below) to `<path>`, one
  JSON object per line.

`--score-out` and `--events` are both optional, and each requires `--play`.

Each positional argument in play mode is either:

- **a song file**, which is used as given: an UltraStar `.txt`, a Frets on
  Fire `song.ini`, a SingStar `notes.xml` or a StepMania `.sm`. Build the
  song with `std::make_shared<Song>(file.parent_path(), file)`, as
  `Songs::reload_internal` does; or
- **a song folder**. Look at the folder's own entries (not subfolders) and
  pick the files whose names match the same regex that
  `Songs::reload_internal` uses, `(\.txt|^song\.ini|^notes\.xml|\.sm)$`
  (case-insensitive), skipping names that match its ignore regex
  `^(\._.*|\.\#.*)$`. If exactly one file matches, use it. If none match, or
  more than one does, that song fails to load; the error message should list
  what was found and tell the caller to pass the song file instead. A folder
  that holds several `.txt` files (for example a duet chart and a
  `license.txt`) is ambiguous, and guessing could play the wrong chart.

Resolve every argument and parse every song header (the `Song` constructor
does that) before the window opens. If any of them fails, play nothing:
write the score file with no songs, emit `exiting`, and exit with code 3.

Exit codes:

| Code | Meaning |
|---|---|
| 0 | Every song was played to its end. |
| 1 | Unchanged from upstream: a fatal error (the `catch` in `main()` that calls `fatalError`), or a program-options parse error other than an unknown option. |
| 2 | Bad play-mode usage: `--play` with no songs, `--score-out` or `--events` without `--play`, an unknown option when `--play` is given, or the events or score path cannot be opened for writing at startup. |
| 3 | A song failed to load: a missing file, an ambiguous or empty folder, or a header that does not parse (all found before any song plays, so nothing is played); or `loadNotes` throwing in `ScreenSing::enter` (play stops at that song, and earlier songs are in the file). |
| 4 | Play was stopped early: someone chose Quit, pressed Cancel in the first second of a song, closed the window, or pressed Alt+F4. |
| 5 | Every song finished, but writing the score file at exit failed. |

Only the score write at exit can produce code 5, and only when the code
would otherwise be 0. When the code is already 1, 3 or 4, a failed write is
logged and the code stays as it is. A failed write after a song (see
"Capture results" below) is logged and never changes the exit code; the
write at exit tries again.

Once every song has a stored result, the run counts as completed with code
0, even if someone quits or closes the window during the last song's
results window. A fatal error still gives code 1.

Upstream `main()` returns `EXIT_SUCCESS` after the main loop, and also when
`po::store` throws `unknown_option` (it prints the usage text first). In the
`unknown_option` catch, return 2 instead when any `argv` entry is exactly
`--play`; otherwise keep the upstream behaviour. Without this, a mistyped
flag such as `--scoreout` would exit 0, which the wrapper would read as
"every song was played".

Have `mainLoop` return an exit code and have `main()` return it. Store the
code on `Game` (or on the play-session object below), because
`Game::finished()` is how every exit path ends the main loop. If
`finished()` is called in play mode before any code has been set, treat it
as a quit with code 4. This covers closing the window and Alt+F4, which call
`gm.finished()` from `checkEvents` in `game/main.cc`.

Play stops at the first song whose `loadNotes` fails rather than skipping
it. The wrapper can see which song failed in `stopped` and can relaunch with
the rest; skipping silently would make the reported setlist differ from what
the wrapper asked for.

### Running the songs

Create one play-session object in `mainLoop` when `--play` is given (pass it
the resolved songs, the output paths and the open events stream) and make it
reachable from `ScreenSing`, the instrument graphs and the vocal engine. For
example, give `Game` a pointer to it that is null outside play mode;
`InstrumentGraph` already holds `Game& m_game`. It owns the song list, the
index of the current song, the results of finished songs, the event writer
and the exit code.

In `mainLoop`, in play mode:

- Call `setSong(first song)` on the "Sing" screen and activate "Sing"
  instead of "Intro". Keep creating all the screens as today, so that any
  code that calls `getScreen("Songs")` or `getScreen("Playlist")` still finds
  them (`Game::getScreen` throws on an unknown name).
- After the main loop, skip `writeConfig(gm)`. Play mode never writes
  `config.xml`.
- Write the score file and emit `exiting` on the way out, including when the
  window is closed.
- The play session lives in `mainLoop`, so it is gone by the time an
  exception reaches the fatal-error `catch` in `main()`. In play mode, catch
  exceptions in `mainLoop` in a `try` that starts at `activateScreen("Sing")`
  and covers the `gm.updateScreen()` call before the `while` loop (that call
  runs the first song's `ScreenSing::enter`) as well as the loop itself.
  In the handler, write the score file for
  the songs that finished with `result` set to `"fatal_error"` and exit
  code 1, emit `exiting`, and rethrow so that `main()` still calls
  `fatalError`.

In `ScreenSing`, only in play mode:

- **Load failure.** In `ScreenSing::enter`, when `loadNotes` throws
  `SongParserException`, upstream activates "Songs" and keeps going. In play
  mode, record the failure, set exit code 3, call `Game::finished()`, and
  return from `enter()` without starting the music. The main loop still
  draws one more frame after `enter()` returns, and with no music playing
  `ScreenSing::draw` would reach the score-window branch. So, in play mode,
  make `ScreenSing::draw` and `ScreenSing::manageEvent` skip capture and the
  score window once the session has an exit code set.
- **Duet and track menu.** In `prepareVoicesMenu`, fill in the same default
  choices that it sets up today (duet mode on; every other player gets the
  second duet track). Do not open the menu and do not wait for
  `m_DuetTimeout`. Upstream already ends the function with
  `if (tracks.size() <= 1) setupVocals();`. In play mode, replace that line
  with a call to `setupVocals()` for every song, so that it runs exactly
  once.
- **Quit and pause menus.** In `createPauseMenu`, show only Resume and Quit.
  Leave out Restart, Skip and Abort (Abort marks the song broken, and
  Restart would mix two attempts into one result). In
  `InstrumentGraph::setupPauseMenu`, leave out Restart. Several instrument
  items go to "Songs" today: Quit in `InstrumentGraph::setupPauseMenu`,
  Quit in `GuitarGraph::setupJoinMenu` and `DanceGraph::setupJoinMenu`, and
  `InstrumentGraph::quit(int)`. Make each of them stop play instead. Every
  Quit, and Cancel within the first second in `ScreenSing::manageEvent`,
  stops play with exit code 4 and calls `Game::finished()`.
- **End of song.** `ScreenSing::draw` skips the score window when
  `game/karaoke_mode` is set and the song has no instrument tracks. In play
  mode, ignore that shortcut and always take the score-window path, because
  that is where the results are captured.
- **Capture results** right before each of the two places that construct
  `ScoreWindow` (in `ScreenSing::manageEvent` when Start is pressed after the
  song has finished, and in `ScreenSing::draw`). At both places the vocal
  engine thread has just been stopped with `m_engine->kill()`, so reading
  `m_database.cur` from the main thread is safe. Capture before the
  `ScoreWindow` constructor runs, because it erases low-scoring players.
  Read singers from `m_database.cur` only when `m_engine` is non-null:
  only the `Engine` constructor clears `cur`, so a song without an engine
  (no vocal track, or no microphones) would otherwise report the previous
  song's singers. Store the song's result in the session and rewrite the
  score file right here, so that a song that reached the score window is in
  the file even if play stops during the results window. If play stops
  during the results window, emit that song's `song_ended` before
  `exiting`.
- **Results window.** Keep it. It still closes after `game/results_timeout`
  seconds through `m_quitTimer`, and Start or Cancel still skips it.
- **Next song.** In `activateNextScreen`, skip `m_database.addSong`, the
  hiscore check, and the switch to "Players" or "Playlist". Instead, emit
  `song_ended` with the result that was stored at capture. Then either call
  `setSong(next song)` and `activateScreen("Sing")` (the screen exits and
  enters again, as Restart already does), or, after the last song, set exit
  code 0 and call `Game::finished()`.

No hiscore name entry, no `Database::addHiscore`, and no `database.xml`
writes in play mode. Give `Database` a way to skip both `load()` and the
`save()` in `~Database` (for example a constructor flag), and construct it
that way in play mode.

### Startup trimming in play mode

- **Song library.** Do not scan. Give `Songs` a way to be constructed
  without calling `reload()`, so that it stays empty and `songs.json` is not
  rewritten. `~Songs` calls `m_thread->join()` unconditionally, so make it
  skip the join when `m_thread` is null. The songs to play never go into
  `Songs`; they reach `ScreenSing` through `setSong`.
- **Backgrounds.** Do not scan. `Backgrounds` calls `reload()` in its
  constructor and joins `m_thread` in its destructor; add a way to skip the
  scan and make the destructor tolerate a null thread. `ScreenSing::draw`
  calls `m_backgrounds.getRandom()` when the song has no background image,
  and `getRandom()` throws when the list is empty. In that case, draw no
  background image; call `fillBG(window)` instead so that the screen
  behind the lyrics is a plain fill.
- **Intro screen.** Skipped, as described above.
- **Web server.** Do not construct `WebServer` in play mode. It is a local in
  `mainLoop`; hold it in a `std::optional` or `std::unique_ptr`.
- **Webcam.** Leave it alone. `ScreenSing::enter` keeps opening it when
  `graphic/webcam` is on.

### Players

Every player in a song gets an integer `player` slot that is unique within
that song. Singers get slots 0 to N-1 in microphone order (the order of
`m_audio.analyzers()`, which is also the order of `m_database.cur`) when the
`Engine` is created in `setupVocals`. Each instrument or dance player gets the
next slot from a per-song counter when it is pushed into `m_instruments` in
`ScreenSing::manageEvent`, and keeps it for the rest of the song. The
counter starts at the number of singers and only goes up, so a slot is
never reused within a song, even after a player is erased from
`m_instruments`. The wrapper may attach names to slots later; Performous
does not know player names.

Each player also has an `input` string: `"mic:" + Analyzer::getId()` for a
singer (for example `"mic:blue"`), and `m_dev->source.toString()` for an
instrument.

`InstrumentGraph::getTrack()` and `getDifficultyString()` return translated
text (they call gettext). Use untranslated names in the JSON: for
`GuitarGraph`, `m_track_index->first` and `diffv[...].name` (the two parts of
`getModeId()`); for `DanceGraph`, `m_gamingMode` and its untranslated
difficulty name. For singers, `track` is the `VocalTrack::name` that the
player sang, and `difficulty` is the `game/difficulty` setting
(`"normal"`, `"hard"` or `"perfect"`; see `data/config/schema.xml`).

`part` is `"vocals"`, `"guitar"`, `"drums"` or `"dance"`, from
`getGraphType()` (`input::DevType`). Bass and keys are played on guitar
graphs, so their `part` is `"guitar"`; `track` tells them apart.

### Score file (`--score-out`)

One JSON document, pretty-printed. Write it atomically (to `<path>.tmp`, then
rename), so that a reader never sees half a file. Write it after each song
finishes and again at exit, so that a crash still leaves the finished songs
on disk. The last write must describe the final state.

```json
{
  "format": "performous-play-scores",
  "version": 1,
  "result": "completed",
  "exit_code": 0,
  "stopped": null,
  "songs": [
    {
      "index": 0,
      "arg": "/songs/Artist - Title",
      "path": "/songs/Artist - Title/Artist - Title.txt",
      "artist": "Artist",
      "title": "Title",
      "players": [
        {
          "player": 0, "input": "mic:blue", "part": "vocals",
          "track": "Vocals", "difficulty": "normal", "score": 7234,
          "line_ratings": { "perfect": 3, "excellent": 5, "great": 8,
                            "good": 4, "ok": 2, "none": 6 }
        },
        {
          "player": 1, "input": "<SourceId::toString()>", "part": "guitar",
          "track": "Guitar", "difficulty": "Expert", "score": 8120,
          "notes_hit_percent": 91.4, "longest_streak": 212,
          "extra_notes": 9, "overdrive_activations": 2, "failed_out": false
        }
      ]
    }
  ]
}
```

Fields:

- `version`: 1. Later versions may add fields and event types without
  changing the version; readers must ignore fields they do not know.
- `result`: `"completed"` (exit code 0), `"load_failed"` (3), `"quit"` (4),
  `"fatal_error"` (1), `"score_write_failed"` (5) or `"in_progress"`.
  `exit_code` is the process exit code. Only the `exiting` event can report
  `"score_write_failed"`, because in that case the file could not be
  written. Only the file written after a song, while play continues, has
  `"in_progress"`, with `exit_code` and `stopped` both `null`; the write at
  exit replaces it.
- `stopped`: `null` when every song finished. Otherwise
  `{"index", "arg", "reason", "message"}` for the song where play stopped,
  with `reason` set to `"load_failed"`, `"quit"` or `"fatal_error"`. If play
  stopped after the current song's result was stored (during its results
  window, or between songs), `index` and `arg` are those of the next song
  that would have played.
- `songs`: only songs that reached the end of the song (the point where the
  score window is created), in play order. `arg` is the command-line argument
  as given; `path` is the song file that was played.
- `score`: `Player::getScore()` for singers, `InstrumentGraph::getScore()`
  for instruments; both are 0 to 10000.

Singers only:

- `line_ratings`: counts of lyric lines by rating. `Player::calcRowRank`
  computes `m_prevLineScore` (0 to 1) when a line ends, inside its
  `m_maxLineScore > 0` branch, which runs once per line. Count the line
  there, on the engine thread, using the same thresholds as the rating text
  in `LayoutSinger` (`game/layout_singer.cc`): above 0.95 `perfect`, above
  0.9 `excellent`, above 0.8 `great`, above 0.6 `good`, above 0.4 `ok`, and
  otherwise `none`. (The screen shows no text at all for lines at or below
  0.5; the file still counts them.) Lines with no scorable notes
  (`m_prevLineScore` set to -1) are not counted.
- Singers have no percent-of-notes-hit, streak, extra-notes or overdrive
  fields. Performous only keeps a running total for vocals, and the file
  must not invent a metric.

Instrument and dance players only:

- `notes_hit_percent`: 0 to 100, over the notes of the track and difficulty
  that the player had at the end of the song. For `GuitarGraph`, count
  chords in `m_chords`: a guitar chord counts as hit when `status > 0`; a
  drum chord counts as hit when `status >= polyphony`, which is the same
  rule that `GuitarGraph::engine` uses to decide that a chord was missed. For
  `DanceGraph`, count the non-mine notes in `m_notes` that have `isHit` set.
  Chords from before the player joined count as missed, which matches how
  the score is normalised.
- `longest_streak`: `m_longestStreak`.
- `extra_notes`: a new counter on `InstrumentGraph`, reset in `unjoin()`.
  - Guitar and drums: increment it in `GuitarGraph::fail` for every call
    except `fret == -2` (a failed tap, which `fail` ignores). That covers a
    pick that matches no chord in `GuitarGraph::guitarPlay` and a drum hit
    that matches no chord in `GuitarGraph::drumHit`. Count it even while
    overdrive is active, when `fail` waives the score penalty: the counter
    is about notes played, not about points.
  - Dance: `DanceGraph` has no penalty for a step that matches nothing.
    Increment the counter when a press in `DanceGraph::dance` finds no
    matching note. Stepping on a mine is not an extra note.
- `overdrive_activations`: guitar graphs only (guitar, bass, keys and drums).
  Performous calls overdrive "God Mode" and "starpower". Increment the
  counter in `GuitarGraph::activateStarpower` when `canActivateStarpower()`
  is true. That function is the only activation point: guitars reach it
  from the God Mode button in `GuitarGraph::engine`, and drums reach it at
  the end of a drum fill in `GuitarGraph::drumHit`. `DanceGraph` has no
  overdrive, so dance entries leave this field out.
- `failed_out`: `true` when `ScreenSing::instrumentLayout` removed the player
  because `dead()` became true from inactivity (`m_dead >= death_delay`, 20
  notes in a row passed with no input). Before the erase, store a final
  snapshot of the player's entry with `failed_out: true` and emit
  `failed_out`. `dead()` is also true after a player picks Rejoin from the
  instrument menu: `unjoin()` sets `m_jointime` to NaN and resets the score
  to 0. Drop such an entry silently; when that person joins again, a new
  graph and a new slot are created.

Every player who took part goes into the file, including players that
`ScoreWindow` would hide for a low score. The file never includes hiscores.

### Live events (`--events`)

Performous logs to stdout: `SpdLogger::initializeSinks` in `game/log.cc` adds
a `stdout_color_sink_mt` at the console log level. It also redirects stderr
into the logger through `StderrGrabber`. Moving the logs off stdout would
risk a loop through that redirect, so events do not go to stdout at all.
`--events` takes a path, and the wrapper can pass a file, a named pipe, or an
inherited descriptor such as `/dev/fd/3`. There is no `-` for stdout.

Open the path at startup (before the window opens) and fail with exit code 2
if it cannot be opened. Write one compact JSON object per line (no embedded
newlines), and flush after each line. Events come from the main thread and
from the vocal engine thread, so guard each write and flush with a mutex.

Every event has an `event` field. Events that happen during a song also have
`song` (the song's index in the play list) and `t`: seconds from the start of
the song, as a number. The one exception is `song_loaded`, which has `song`
but no `t`. For events from the main thread, `t` is
`m_audio.getPosition()`. It can be negative during the lead-in, because
instrument songs start at -5 seconds. For vocal events, `t` is the time of
the engine step that produced them (`Engine::TIMESTEP` times the player's
`m_pos`, as `Player::update` computes `endTime`). Events outside a song
leave out `song` and `t`.

New event types and new fields may be added later. Readers must ignore event
types and fields that they do not know.

The events in version 1:

| `event` | When | Other fields |
|---|---|---|
| `song_loaded` | End of `ScreenSing::enter`, after `loadNotes` succeeded. Has `song` but no `t`. | `arg`, `path`, `artist`, `title`, and `vocal_tracks`, `instrument_tracks`, `dance_tracks` (arrays of track names) |
| `song_started` | When play mode starts the music: the end of `setupVocals`, where it calls `m_audio.pause(false)`. | none |
| `player_joined` | Singers: in `setupVocals`, one event per microphone after the `Engine` is created. Instruments: when `InstrumentGraph::doUpdates` first sets `m_ready` (the join menu has closed and the track and difficulty are chosen). | `player`, `input`, `part`, `track`, `difficulty` |
| `score` | Singers: once per lyric line, at the same point where `line_ratings` is counted. Instruments: at most once per second of song time while the player is in the song, and only if the score changed since the last event. | `player`, `score`; singers add `line_rating` (the bucket name); instruments add `streak` |
| `streak` | Where Performous already shows its "Streak!" popup: in `GuitarGraph::engine` every 50 notes and in `DanceGraph::engine` every 10 notes (`getNextBigStreak` in each file). | `player`, `streak` |
| `overdrive_on` | In `GuitarGraph::activateStarpower`, each time it activates (also when it activates again while already active). | `player` |
| `overdrive_off` | In `GuitarGraph::engine`, the first frame where `m_starpower.get()` drops below 0.01 after an activation. `m_starpower` is an `AnimValue` that fades by itself, so keep a flag that is set on activation and cleared when this event fires. | `player` |
| `failed_out` | Right before `ScreenSing::instrumentLayout` erases a player that went idle (see `failed_out` above). | `player`, `score` |
| `song_ended` | In play mode's `activateNextScreen`, after the results window. `t` is the position at which the results were captured. | everything in that song's entry in the score file except `index`, which the `song` field already carries: `arg`, `path`, `artist`, `title`, `players` |
| `exiting` | Last line, just before the process exits. No `t`. | `result`, `exit_code`, `stopped` (same meanings as in the score file) |

Instruments have no phrase markers in Performous, so the running score for
instruments is sent once per second of song time instead of once per phrase.

To emit vocal events, let the `Engine` loop (`Engine::operator()` in
`game/engine.cc`) notice after each `Player::update` that the player counted
a new line, and call the play session from there. The `Engine` is created
in `ScreenSing::setupVocals`, which can pass it the session pointer.

## Verification

1. Build as usual (for example with a preset from `CMakePresets.json`).
   The build must succeed with the web server both enabled and disabled
   (`-DENABLE_WEBSERVER=OFF`).
2. Add unit tests under `testing/` (add the new test file and the new
   `game/` source to the lists in `testing/CMakeLists.txt`) for:
   - resolving a song argument: a file; a folder with one chart; a folder
     with no chart; a folder with two `.txt` files; a `._` junk file that is
     ignored;
   - the line-rating buckets at and around each threshold (0.4, 0.6, 0.8,
     0.9, 0.95) and -1 not being counted;
   - building the score document: field names, `version`, `stopped`, and
     dance entries without `overdrive_activations`;
   - formatting an event line: one line, no embedded newline, `event`
     present, `t` left out for `song_loaded` and `exiting`.
   Run them with `build/testing/performous_test` and a `--gtest_filter`
   that matches the new suites.
3. If the machine can open a window and play audio, run with a short test
   song (any UltraStar `.txt` with its audio file in the same folder) and a
   copy of the config folder:
   ```sh
   cp ~/.config/performous/config.xml /tmp/config.before   # path differs per OS; see PathCache::getConfigDir()
   performous --play --score-out /tmp/score.json --events /tmp/events.jsonl "/path/to/Test Song"
   echo "exit=$?"                                           # expect 0
   jq . /tmp/score.json
   jq -c . /tmp/events.jsonl                                # every line parses
   jq -r .event /tmp/events.jsonl                           # song_loaded ... song_ended, exiting
   cmp ~/.config/performous/config.xml /tmp/config.before   # unchanged
   ```
   Also check:
   - Two song arguments: both play in order; two entries in `songs`.
   - Quit from the pause menu during the second song: exit code 4, one song
     in the file, `stopped.reason` is `"quit"`, and the last event line is
     `exiting`.
   - A song argument that does not exist: exit code 3 before the window
     opens, and an empty `songs` array.
   - `--play` with no songs, `--score-out` without `--play`, and `--play`
     with a mistyped option such as `--scoreout`: exit code 2.
   - `database.xml` and the `songs.json` cache have the same modification
     time as before the run.
   - The log shows no library scan ("Scanning directory=...") and no web
     server start.
   - A duet song starts singing without showing the duet menu.
   - Running without `--play` behaves exactly as before: intro screen, song
     browser, hiscores, and the config is saved on exit.
4. If songs cannot be played on the machine (no display or no audio
   device), say so in the PR, and verify the rest by reading the code:
   that every `ScoreWindow` construction site captures results first, that
   every way out of `ScreenSing` in play mode either moves to the next song
   or sets an exit code and calls `Game::finished()`, that `writeConfig`,
   `Database::save` and `Songs::reload` cannot run in play mode, and that
   every behaviour change is guarded by the play-mode check.

Do not make any other changes.
