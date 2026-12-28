# Changelog

## 0.3.13

- **Asked for the command after a pause.** Someone who says the wake word
  and waits to hear they were heard is asked for the command: when nobody
  speaks 2 s after it, the satellite plays a new sound, three steps up,
  softly, and goes on listening, so the command can be said then or over
  the sound. Voice Support now has Home Assistant ask with a spoken
  "Uh-huh?", ending speech-to-text and listening again; here nothing said
  over the sound is lost, and speech-to-text doesn't hear the sound's echo
  (unless someone talks over it). On wherever the call's sounds play, but
  not at night: **Ask after a pause** and how long to wait are under End of
  speech on the Settings page, and an area may have its own.
- **The intercom: who speaks is heard, and no squeal.** A quiet room's noise
  on the Voice PE's microphone was louder than what the intercom took for
  someone speaking. Whichever satellite was heard first kept the floor on
  its noise alone, so its room's noise came through at full volume and the
  person actually speaking was turned down: far away, under noise. Someone
  speaking is now told from each room's own noise, a satellite's echo of the
  other isn't taken for a voice, and with nobody speaking both rooms are
  faint rather than open, which is what let the two ring. A squeal that
  starts anyway is cut within a moment and kept away for the rest of the
  intercom. Rumble below a voice is left out.
- **A stray word before the command is left out.** Speech-to-text sometimes
  hears the end of "Nabu" as a word of its own ("Blue. What's the
  weather?"). When the whole transcript matches no command, it is matched
  again without a word or two set apart at its start, as built-in answers
  already were; words run into the command ("don't turn on ...") are never
  left out. A first "and" ("And turn off the lights.") is no longer taken
  for two commands said together.
- **Sessions: a near miss doesn't open the session.** On the Sessions
  list, a click just beside a row's play button plays or pauses it, and one
  beside Said / Not said does nothing: labeling no longer drops you out of
  the list. A click on the rest of the row still opens the session.
- **Spanish: "la", "los" and "las" are articles.** After a command to the
  fan, "enciende la luz del estudio" was heard as "enciende ventilador luz
  del estudio" and turned on the fan. Only "lo" and "eso" stand for what was
  last spoken of now.
- **Spanish: soundtracks.** "Pon la banda sonora de Interstellar" searched
  for an artist named "sonora de interstellar": "banda" is a band too.
  "Banda sonora de" and "BSO de" ask for an album now.
- **Music found without what its title has in brackets:** "Interstellar"
  didn't find "Interstellar (Original Motion Picture Soundtrack)". A title is
  compared without its brackets too, and one just as it was said still wins.
- **The conversation agent gets ready while you speak.** As Home
  Assistant's own Assist does, the agent that will answer (the home's, or
  the one that asked a question) is told to prepare once the wake word is
  taken. One that prepares, a local LLM say, can answer sooner; others are
  unchanged.
- **Sentence triggers: the sentence said is the one sent.** In an automation
  with a sentence for each radio station, each taking the same lists of
  rooms ("spiel wdr 4 im {area:raum1} und {area:raum2}", "spiel springsteen
  fm im ..."), Home Assistant was sent the first station's sentence with
  the rooms said, so that station's trigger ran. Now it is sent the
  sentence the words heard match.

## 0.3.12

- **Meaning and the GLiNER fallback work again:** 0.3.11's images were
  built with tokenizers 1.0, released that day, which dropped what they
  use -- "'tokenizers.Tokenizer' object has no attribute 'encode'" -- so
  commands not heard exactly, Home Assistant triggers by meaning and yes or
  no to a follow-up failed. tokenizers is kept below 1.0.

## 0.3.11

- **"Okay Nabu" and "Hey Jarvis" checked more closely**, as Voice Support
  0.4.0 does. One the verifier refused because it sounded more like "okay
  now" (or another near miss) gets the second opinion too, and the second
  opinion can refuse one the verifier accepted when it is sure that was not
  it. Of the wake words Voice Support's users reported, most because it got
  them wrong, 494 of 589 "Okay Nabu" are now judged right instead of 469
  (247 of 328 real ones accepted instead of 239, 247 of 261 that were not
  refused instead of 230), and 116 of 120 "Hey Jarvis" instead of 107 (#72).
- **Wake word sensitivity** on the Wake words page: **Fewer false wakes**,
  **Balanced** (the default) or **Fewer misses**, for a home whose
  satellites wake when nobody called them, or don't answer often enough. It
  moves only close calls. On those reports, fewer misses accepts 272 of the
  328 real "Okay Nabu" and lets 22 false wakes through; fewer false wakes,
  227 and 6 (#72).
- **Automations can ask a question and hear the answer.** The
  integration's new `voice_incubator.ask_question` action has a satellite
  chime, say the question and listen without a wake word; what was said
  comes back as a response variable, matched to the automation's answers
  as Home Assistant's own `assist_satellite.ask_question` does: `id`,
  `sentence`, `slots`. Nothing said gives `id: null`. Needs the updated
  integration and the Voice Incubator firmware (#20, #28).
- **Timers named like a command's word:** a timer named "Stop" (or
  "cancel", "add", "time") kept its name, and those of timers started after
  it, from being heard until it ended -- "Could not rebuild with the running
  timers: ... 'stop' is also a keyword of this intent" -- as did two named
  alike ("Tea" and "tea"). Each is heard by name now, "cancel the stop
  timer" too, and "the stop timer" answers "Which timer?" (#71).
- **Review wake recordings** after pressing Done on the People page. Listen
  to takes that didn't match the speaker and keep the ones they said (#65).

## 0.3.10

- **Sessions labeled with their wake word:** was the wake word **Said** or **Not
  said** -- a false wake, or a rejection that was right or wrong -- pressed on
  the session's row in the list, or on its page. Labeled sessions are kept until
  deleted (beyond the limit, and through Clear). The Sessions page shows all,
  the wake words rejected, or the labeled, and **Download** zips the kept
  sessions shown, recent or not: each one's audio and trace, and
  `metadata.jsonl` with a line for each (its label, wake word, how Kaldi and the
  second opinion judged it, who said it, what was heard). One session downloads
  from its page.
- **Sessions played from the list,** with who said it. A kept session's row has
  a play button, and plays at about one loudness (satellites' recordings are
  often quiet), one at a time. Its speaker shows by name, in their ring color,
  or as Unknown when their voice wasn't recognized.
- **Speech-to-text starts after the wake word**, where Voice Support places its
  end: where Parakeet finds "okay nabu" ending, never before Kaldi's end of it,
  and after a refusal the second opinion overturned, no more than 0.3 s before
  the detection. A command that ends before that is found doesn't wait for it:
  it starts 20 ms after Kaldi's end. It started at Kaldi's end, and Home
  Assistant Cloud now and then heard the end of "Nabu" as a word ("Move. How
  many days until..."). A session's page says where it started.
- **A template's wrapped lines are said as one sentence.** A reply from a Home
  Assistant template whose lines are wrapped and indented ("is 3 degrees and
  cloudy" over five lines) was said a line at a time, with pauses between them
  and a lone stop at the end (OHF-Voice/apps#26). Its lines are joined back up,
  as Piper's own server does. A line after one that ends a sentence, one
  starting with a bullet or a number, and a blank line still start anew.
  Streamed replies too.
- **Auto names** (Names page): voice hears what Assist would -- each device
  exposed to Assist by its Home Assistant name and aliases, each area and floor,
  and the library's commands for them, each version at least one device can
  carry out. Nothing is saved: it follows Home Assistant as it changes, and the
  names given on the Names page come back when it is turned off. Unlocking and
  opening covers come only with **Unlock and open** on. A whole house name two
  devices have is heard for neither. A command auto names added is saved once
  changed (turned off in an area, say); deleted, it is saved turned off
  (OHF-Voice/voice-incubator#19, OHF-Voice/voice-incubator#23).
- **"May be misheard"** on the Names page: a device name with a code in it
  ("0afaa1"), or a word the pronunciation dictionary doesn't have (English).
- **Music Assistant accounts** on the People page: set a username to search and
  play music from that person's sources (OHF-Voice/voice-incubator#64).
- **Spanish hears "decime":** decir said to _vos_, as in Argentina and Uruguay
  -- "decime la temperatura", "decile a la cocina que...", "decilo otra vez" --
  beside "dime" (OHF-Voice/voice-incubator#59).
- **A room in a Home Assistant sentence trigger, by meaning:** "spiel WDR 4 in
  der Küche" ran nothing when the trigger sentence closest in meaning had a
  value list's room in it ("spiel wdr 4 in Küche"): "heard area Küche, which it
  doesn't take" (OHF-Voice/voice-incubator#57). A room that sentence says is
  taken. A room it doesn't say still runs nothing.

## 0.3.9

- **Timer ringing switch.** Each satellite has a Timer ringing switch in Home
  Assistant, as the Voice PE's own firmware has (OHF-Voice/voice-incubator#49).
  It is on while a timer, an alarm or a reminder rings there. Turning it off
  stops the ringing, as "stop" would. Turning it on rings the satellite, so an
  automation can ring it. Needs the integration's 0.3.0.
- **Timers are Home Assistant's own timer lists**, from Home Assistant 2026.12
  with the integration's 0.3.0. Its timers card shows them, and can add, pause,
  cancel or remove a timer. Removing a ringing timer stops the ringing
  (OHF-Voice/voice-incubator#49). Its Assist finds them too ("how long is left
  on the pizza timer?" from a phone), by area. The lists keep their names and
  areas (`voice_timer_list.kitchen_timers` is now `timer_list.kitchen_timers`).
  Automations should move to the `timer_list.timer_*` triggers: the
  `voice_incubator.timer_*` ones still work until a later release. An
  integration from before keeps working as it did.
- **"Eleven fifty-five" is 11:55.** An English alarm or reminder said with
  hyphenated numbers, as speech-to-text writes them, was set for the hour alone:
  11 AM (OHF-Voice/voice-incubator#53). "Seven-thirty" and "twenty-five past
  six" lost their minutes too. And "in 3 days at 7" is 7:00 in three days, not
  3:07.
- **An alarm isn't set twice.** Asked for one at a time an alarm already rings
  -- the same one, or a repeating one on its next time -- the satellite says
  "There's already an alarm set for 11 AM." rather than adding another to the
  calendar (OHF-Voice/voice-incubator#54). In every language (machine-translated
  outside English).

## 0.3.8

- **Satellites by address.** For satellites mDNS doesn't reach -- on another
  VLAN, or a container's own network -- Settings lists them by host name or IP
  address, with a port when it isn't 6055. Each is asked once which satellite
  it is, then served as any other, and followed to its new address when its
  lease moves (OHF-Voice/voice-incubator#3, OHF-Voice/voice-incubator#24).
- **"Repeat that" says again what the satellite said last:** an answer, an
  announcement or a timer -- "say that again", "what did you say", "pardon"
  (OHF-Voice/voice-incubator#45). A new command in the library's Satellites
  group, in every language; "repeat" alone is still the music's.

## 0.3.7

- **"Okay Nabu" is heard however Nabu is said:** "NAB-oo", "NAH-boo" or
  "nuh-BOO". "NAH-boo", the way German speakers say it, was refused as the
  rival "okay nahbu" (OHF-Voice/voice-incubator#37), and British speakers lost
  to "okay nabby". On the Wake Word Collective's recordings, German wake words
  are accepted 86.6% of the time instead of 53.9%, Swiss German 88.3% instead
  of 40.5%, British 92.5% instead of 65.5%.
- **Home Assistant's sentence triggers are heard as examples in German and
  Dutch.** Every one was matched only on the transcript, so the meaning
  fallback couldn't choose it (OHF-Voice/voice-incubator#47).
- **"Display an" is no longer Never mind.** Outside English, meaning weighed a
  sentence only against the home's own commands: with few of them, a request
  the home has no command for came closest to Never mind, and nothing happened
  (OHF-Voice/voice-incubator#38). Every language now has English's everyday
  requests to weigh it against, and Never mind is run for a sentence like it
  only when meaning is as sure as it must be to run any command. One said
  loosely ("Nein danke") may now get "Sorry" instead.
- **Each language starts with the time, the date and Never mind.** A home
  first run in one language and then in another had them only in the first,
  and nothing answered in the new one until commands were added by hand
  (OHF-Voice/voice-incubator#41). Now each gets them the first time the app
  runs in it; deleted, they stay deleted.
- **A commands file from a later version still loads.** A top-level key this
  version doesn't know is kept as it is and logged, instead of no commands
  being heard at all, so going back a version keeps working.
- **A speech-to-text entity can overrule a misheard name.** With one on
  "Always run" (Home Assistant Cloud's, say), a sentence it heard as another
  command, or with other names, is no longer taken as is: "turn off Home
  Assistant light", heard as "all the systemistant light", turned off the
  office.
- **Wake words run faster on the Voice PE** with firmware 2026.11.25 or later:
  the app aligns a wake word's weights for the firmware's esp-nn kernels
  (okay_nabu 1.0 ms per run, 1.9 ms with an older app, 3.8 ms on older
  firmware). Older firmware reads them as before.

## 0.3.6

- **Home Assistant Cloud's voice is heard over the call.** On a satellite
  without a media player, a voice that streams its audio (Home Assistant
  Cloud, Wyoming) was read as empty, and Piper said every reply instead
  (OHF-Voice/voice-incubator#34).
- **An agent that acts without a word is done,** not "Sorry, I didn't
  understand": the acknowledgement sound, or at night the blink for done
  (OHF-Voice/voice-incubator#33).

## 0.3.5

- **Announcements need a place.** "Announce dinner is ready" alone no longer
  goes to every satellite: say an area or a floor ("announce dinner is ready
  in the kitchen"), or a whole-house word from the new "everywhere" list
  ("tell everyone dinner is ready", "announce dinner is ready to the whole
  house"). The same in all 9 languages, with their own words.
- **Each person's own conversation agent.** What nothing here understood
  goes to the speaker's agent, picked on their page under People, else the
  home's; its answers can have a voice of their own. Conversations are kept
  by agent and area, and an agent's question is answered to the agent that
  asked it. Test it can take a person as the speaker
  (OHF-Voice/voice-incubator#7).
- **The chosen voice on satellites without a media player.** A satellite set
  to one of Home Assistant's text-to-speech voices but with no media player
  there was answered by Piper; that voice's audio is now played over the
  call. If it fails on a sentence, Piper says the rest
  (OHF-Voice/voice-incubator#30).
- **Satellites are found after the app restarts, even if they answer no mDNS
  queries.** Each one's last address is kept and dialled at start; a
  satellite on weak Wi-Fi stayed unfound until it was power-cycled
  (OHF-Voice/voice-incubator#21).
- **Replies at 48 kHz on firmware that takes it.** Firmware with protocol 3
  gets replies at 48 kHz, so speech keeps what's above 8 kHz; Piper is
  resampled once, straight from its own rate. Older firmware stays at
  16 kHz.
- **Settings is a page of its own,** no longer a tab of Whole Home, with
  Pronunciations as one of its tabs in Kaldi mode. The app's version is
  shown at the top right.
- **Sessions:** through Wyoming, Home Assistant's speech-to-text and the
  conversation agent given its words are paired on the Sessions list and
  link to each other. Each step also shows its time since speech ended
  (OHF-Voice/voice-incubator#29).

## 0.3.4

- **The web UI opens again.** Its port is now one the Supervisor picks
  instead of 8099, which another app on the host's network could hold.
  That change reached the app store before the app did, so 0.3.3
  installed or updated since then sent the web UI to a port nothing
  listened on: "502: Bad Gateway" (OHF-Voice/voice-incubator#25,
  OHF-Voice/app-voice-incubator#3).

## 0.3.3

- **Satellites stay connected on a weak Wi-Fi link.** Missed mDNS
  refreshes expired a satellite's record while it was still there, which
  ended its session; nothing reconnected until it was found again, ~50
  minutes in one report. A session now ends only on its own connection and
  keeps reconnecting to the last address it had, and a satellite whose
  name got no answer is asked again (OHF-Voice/voice-incubator#18).
- **Home Assistant restarting, or starting after the app, is waited for.**
  The app read it before its integrations were loaded: the integration
  stayed "not loaded" and the home's sentence triggers were missing until
  the app was restarted. Now nothing is read until Home Assistant says it
  has started (OHF-Voice/voice-incubator#15, OHF-Voice/voice-incubator#1).
- **Voice Incubator as its own conversation agent doesn't loop.** With the
  fallback agent set to Voice Incubator's Wyoming agent in Home Assistant,
  a sentence it didn't know was asked of itself again and again. It's now
  said "Sorry, I didn't understand that" once, with a warning in the log to
  choose another agent (OHF-Voice/voice-incubator#9).
- **The integration is installed from the Marketplace,** which HACS became
  in Home Assistant 2026.11, with no restart (OHF-Voice/voice-incubator#12).
- **The integration notice is shown once,** its state in plain words ("is
  not loaded in Home Assistant", not "not_loaded").
- **A device heard only in its area, said with that area elsewhere, says
  so:** "the Fan in the Office can only be controlled from there", not
  "there's no Fan here, only in the Office".
- **Sentence triggers win over an area's own commands as good as them,** as
  Home Assistant runs a trigger before its intents.
- **English:** "change the lights to blue" sets the color and color
  temperature; "what's the time" and "tell me the time" tell it, like the
  date.

## 0.3.2

- **Small boxes don't run out of memory building the home's sentences.**
  Every new sentence was embedded in one run of the model, and a run's
  memory grows with its size: 300 sentences added 713 MB, which got the
  app killed (signal 9) on an HA Blue right after loading embeddings. They
  now go 16 at a time.
- **Enrolling a speaker doesn't fail on a cut-off audio frame.** With its
  outgoing buffer nearly full, a device could end a frame halfway through
  a sample. Enrollment then failed with "buffer size must be a multiple of
  element size", and the rest of the audio was read a byte off. The half
  sample is now joined to the next frame.

## 0.3.1

- **Updating from 0.2 works.** The language now defaults to English, what
  0.2 spoke. 0.3.0 had no default, and the update failed: the Supervisor
  restarts the app after updating it, and refused to without a language.
  The app was updated all the same, and stopped; picking a language on its
  Configuration tab starts it again.
- **Enrolling a speaker no longer crashes on older x86 CPUs.** Silero VAD
  (pysilero-vad 3.4.0) needed AVX2, so on CPUs without it (many Celeron,
  Atom and Pentium boxes) the app exited with signal 4 as soon as Silero
  loaded: enrolling, and ending a command. pysilero-vad 3.4.1 picks the
  best instructions the CPU has when it loads.
- **Alarms take times as speech-to-text writes them.** "Five fifty" written
  as 5.50, "five oh one" as 5-0-1 and "five seventeen" as 517 set the alarm
  for that time; in a reminder they're times after "at" or "by", or before
  am or pm. "7 a.m." is 7 AM, not 7 PM. Times are said naturally: "5 PM",
  not "five zero zero P M", and ":07" as "oh seven".
- **Home Assistant devices with three-part identifiers don't break the
  connection.** Some integrations register them, which stopped the
  catalog from loading.
- **Free text keeps its last words.** Text that ends in "you" keeps it,
  "announce that I love it" ends on "it", and a "please" after it
  ("announce dinner is ready please") is left out instead of losing the
  command.

## 0.3.0

- **The app's language is picked on its Configuration tab, and it has no
  default.** Updated from 0.2, the app won't start until one is picked.
  German, Spanish, French, Italian, Dutch, Polish, Russian and Ukrainian
  now have English's commands, versions, slots, lists and actions, alarms
  and reminders on the calendar, and two commands said together. The
  language's speech model is downloaded at the first start. Piper's voices
  are the language's, and GLiNER is English only.
- **Wake word training is installed from the Wake words page.** TensorFlow
  is no longer in the image (3.0 GB down to 1.1 GB on amd64), and the
  training kit no longer has to be copied in by hand. Install downloads
  about 1.2 GB on amd64 and 900 MB on aarch64, and takes about 4 GB in the
  data folder. Remove frees it again. Updates keep it, and backups leave it
  out.
- **A training voice that won't download fails the training.** It used to
  wait without saying anything, trying again every 30 s; now the training
  stops after three tries and says why.
- **Wake words are trained with the new libritts_r voice.** It has 904
  speakers where the old one had 2306, with other ids. A saved speaker it
  no longer has speaks with the voice's default.
- **A command said right after the wake word isn't missed.** Silero now
  starts listening on the quiet before the wake word. Started on "okay",
  it scored a plainly said command 0.36, under the 0.5 that starts it,
  and the call ended "no speech was heard".
- **Adding from the library is quick.** The library's sentences are
  embedded in the background after the first build (100 s once on an HA
  Green), so adding 12 commands no longer takes 23 s. The Add buttons say
  "Adding…" until the commands are recognized.
- **The app's logo reads in dark mode too.** The Supervisor shows one logo
  for both themes, and its dark gray wordmark all but disappeared on a dark
  card; it is blue now.

## 0.2.1

- **Wake words are verified on the AEC capture.** The VPE's AGC capture
  sometimes sits about 35 dB down, and near misses ("okay natalie") got
  through on it. The command is still heard on the AGC capture; a call
  without AEC audio is verified as before, and `--wake-capture agc` puts it
  back for every call.
- **The second opinion doesn't overturn a near miss.** A wake word Kaldi
  refused is no longer accepted on the ratio when it sounds more like one of
  37 of "okay nabu"'s confusables ("okay natalie", "okay taboo" with a long
  last vowel) than like it. The call's trace says which.
- **Sentence triggers are known by their sentence.** An automation with no
  description is known to the fallback by its first sentence, each slot by
  its name ("how is the sport game going in city"), not its name: GLiNER
  scored "Game info" 0.27 for "how's the basketball game going in New
  Orleans?", too unsure to run it, and the sentence 0.96. Hints say it the
  same way.

## 0.2.0

- **Voice Labs is Voice Incubator.** As a Home Assistant app it is a new
  one (slug `voice_incubator`): what Voice Labs kept doesn't come along by
  itself. Everything new since Voice Labs is in the source's
  [changelog](https://github.com/OHF-Voice/voice-incubator/blob/v0.2.0/CHANGELOG.md#020).
