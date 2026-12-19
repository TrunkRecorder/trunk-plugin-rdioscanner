# Rdio Scanner for Trunk Recorder Pro

Uploads the calls [Trunk Recorder Pro](https://github.com/TrunkRecorder/trunk-recorder-pro)
records to an [Rdio Scanner](https://github.com/chuot/rdio-scanner) server,
so they can be listened to there. It does what Trunk Recorder's built-in Rdio
Scanner uploader does. It uploads to [ThinLine Radio](https://github.com/Thinline-Dynamic-Solutions/ThinLineRadio)
too, which takes calls the same way.

## What it needs

- **Trunk Recorder Pro with plugin copies** (built on trunk-recorder-plugin 0.24). For an older
  Trunk Recorder Pro, use rdioscanner 0.1.14.
- **An Rdio Scanner server**, with an API key (from the API keys section of its
  administration page) and a system set up for each system you upload.
  With ThinLine Radio, make the key on the **Uploads** tab of Admin → API Keys: a
  **Site Control & Thinline Core** key is refused.
- **Optionally, an M4A encoder.** Calls are sent as M4A when there's one, and
  as WAV when there isn't. On macOS one is built in; on Linux and Windows,
  install [ffmpeg](https://ffmpeg.org).

## Settings

Set once for each copy of the plugin:

| Setting | |
|---|---|
| **Server** | Your Rdio Scanner's web address, the one you open it with (like `http://192.168.1.20:3000`). The upload's address (`…/api/call-upload`) works too. |
| **API key** | From the API keys section of Rdio Scanner's administration page. One key uploads every system (Rdio Scanner can limit a key to some systems). |

To upload to another server, or with another key, add another copy of the plugin in
**Setup → Plugins**, with its own server, key and systems.

For each system:

| Setting | |
|---|---|
| **System ID** | The system's ID in Rdio Scanner. A system without one isn't uploaded. |
| **Talkgroups** | **Every talkgroup**, **Only some** or **All but some**. |
| **Only these** | With **Only some**: upload these talkgroups and no others. |
| **Except these** | With **Only some** or **All but some**: never upload these. |

A system with several sites has a row for each of them on its card in Setup. A site that's a system
of its own in Rdio Scanner gets its own **System ID** there (same server, same key): every call it heard
goes to it, and a call two such sites heard goes to both. A call only the system's other sites heard goes
to the system's. With no System ID for the whole system, only the calls a site of its own heard are
uploaded.

Talkgroups can be numbers, ranges or patterns: `1000-1099` is every talkgroup
from 1000 to 1099, `*` stands for any digits and `?` for one, so `507*` is
every talkgroup starting with 507 and `12???` every five-digit one starting
with 12. Separate them with commas or spaces. The plugin won't start with an
entry that's none of these, and says which. Lists saved before the menu still
apply (the log says so); choose the menu once to see them on the card.

## What it does with calls

For each recorded call of a system with a System ID, it sends Rdio Scanner the
call's audio and the fields Trunk Recorder sends: talkgroup and its names,
frequency, start time, the radios heard, the talkgroups patched with it, and
error counts. Encrypted calls are never sent.

If the server can't be reached, the plugin tries the call again after 10
seconds, 1 minute, 5 minutes and 15 minutes, and shows how many calls are
waiting. Calls still waiting when recording stops are kept, and sent when it
starts again. A call the server refuses (a wrong API key, missing details)
is marked failed and not tried again, and so is one that answers with a web page:
the server's address is wrong (a path after it, or a proxy's page).

A system can have several sites. A call heard on more than one is saved once,
from the site that heard it best, and sent once, to the system's Rdio Scanner
system: one Rdio Scanner system for all the sites.

## Coming from Trunk Recorder

Trunk Recorder's plugin settings: `server`, and each system's `systemId`; set its talkgroups with
the **Talkgroups** menu. Trunk Recorder gives each system an `apiKey`; here the key is the copy's,
so systems with different keys go in copies of their own.
Trunk Recorder systems that are sites of one system (`multiSite`) are one
system here, uploaded with the first one's settings.

## Building

```sh
cargo build --release
trunk-pro plugin run ./target/release/rdioscanner ~/TrunkRecorderPro --settings examples/settings.json
```

## License

GPL-3.0-or-later, like Trunk Recorder.
