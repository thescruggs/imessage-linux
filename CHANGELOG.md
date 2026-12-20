# Changelog

## Unreleased

* **`shared_profiles = false`: names and photos from contact cards
  only.** A new daemon option (`config.toml`, `--shared-profiles`,
  `IMESSAGED_SHARED_PROFILES`; default `true`) turns off fetching the
  names and photos contacts share in Messages from iCloud (CloudKit).
  With it off the daemon never renews the iCloud session for that, so it
  does not need the anisette source in normal running; the iPhone puts
  shared names and photos on the contact cards and the iCloud contacts
  sync (CardDAV) brings those. Shares are still recorded, so turning it
  back on fetches them; names and photos fetched earlier stay.
* **Fixed: "not logged in" after starting without a network.** A daemon
  started offline (boot without a cable) tried to resume the saved
  session once, gave up after 90 s, and never tried again: once the
  network was there it said `connected` but answered every send and read
  receipt with `not logged in` until it was restarted. The startup resume
  now keeps trying until it works (or a login / logout / shutdown takes
  over), and no longer blocks `imsg login` while it waits.
* **Fixed: shared names and photos asking for `imsg login` for no
  reason.** When the anisette source or the network did not answer while
  the iCloud token was renewed, the daemon took that for Apple wanting a
  fresh sign-in, which stuck until a login. It now checks the real reason
  first and tries again later (15 min) unless Apple really said no.

## 0.2.1

* **kmessages: Mark All as Read.** A toolbar button above the chat list
  (enabled while anything is unread) marks every unread conversation read
  at once, as if you had opened each one: read receipts go out for
  iMessage conversations, none for text messages. Useful for text
  messages (SMS / RCS) read on the iPhone: unlike iMessages, those are
  not marked read here by the phone.

## 0.2.0

* **iCloud contacts, without the Mac.** The daemon now syncs your
  contacts from iCloud itself, over CardDAV with an app-specific password
  (create one at appleid.apple.com → Sign-In and Security → App-Specific
  Passwords), and keeps them current every hour (`contacts_sync_minutes`,
  default 60, `0` = only on request). Sign in with the new `imsg contacts
  login` (also `logout [--remove-cards]`, `sync`, `status`, all with
  `--json`) or in kmessages Settings → iCloud Contacts; `imsg status`
  shows a `contacts` row. Each contact is
  `~/.local/share/kpeoplevcard/icloud-<id>.vcf` with its photo embedded
  (linked photos are fetched); groups are skipped; only changed cards are
  fetched again. The password is checked with iCloud before it is saved,
  sealed with the state key. New D-Bus methods `SetContactsAccount`,
  `ClearContactsAccount`, `SyncContacts`, `GetContactsSync`, signal
  `ContactsSyncChanged` and `GetStatus.contacts_sync`
  ([docs/DBUS.md](docs/DBUS.md#contactssyncstatus)). The cards are
  written without vCard property groups (Apple's custom labels such as
  `item1.TEL`), which KPeople's reader would otherwise drop, so
  custom-labelled numbers and emails resolve in kmessages too.
  `tools/carddav_probe.py` walks the CardDAV steps against iCloud by hand
  for diagnosing. The systemd unit now creates the vCard folder and
  allows writing it (`ReadWritePaths=`; the home directory stays
  read-only otherwise). **Upgrading a hand-installed unit:** add
  `ReadWritePaths=%h/.local/share/kpeoplevcard` (or reinstall
  `packaging/systemd/imessaged.service`), or the sync fails with
  "Read-only file system". Settings → iCloud Contacts offers **Change
  App-Specific Password…** while signed in (before, only after Apple
  refused the old one).

* **`imsg sync-mac` no longer copies contacts**: it syncs pins (the
  default) and, with `--backgrounds`, transcript backgrounds; `--contacts`
  and `--contacts-dir` are gone, as is the `contacts` part of its
  `--json` output. The `mac-*.vcf` cards it wrote are replaced by the
  iCloud ones on the first successful sync. Contacts from Google or other
  non-iCloud accounts on the Mac are therefore no longer included.
  `tools/mac-contacts-export.sh` is removed.

## 0.1.15 (2026-10-25)

* **One conversation per person.** When a contact card (the vCards `imsg
  sync-mac` copies from the Mac) has both an email address and a phone
  number, the daemon now keeps a single chat for them, as Messages on the
  iPhone does: existing separate chats are merged (messages, unread state,
  pin, background), new messages from either address land in it, and
  replies go to the address the person last wrote from. New settings
  `link_contacts` (default `true`) and `contacts_dir`; see
  [docs/DAEMON.md](docs/DAEMON.md#contact-links).

* **New: `imsg-bridge`, imessaged over the tailnet**
  ([docs/BRIDGE.md](docs/BRIDGE.md)). A small service next to the daemon,
  an ordinary D-Bus client of it, that re-exposes the messaging part of
  the API as HTTP plus one WebSocket event stream for remote clients (the
  portable Windows client, [docs/PORTABLE-WINDOWS.md](docs/PORTABLE-WINDOWS.md)).
  It listens on this host's Tailscale addresses only (looked up through
  tailscaled's LocalAPI, retried every 5 s until Tailscale is up; never
  `0.0.0.0`) and requires both an allowed tailnet peer (LocalAPI whois:
  your own login or `tag:imsg-portable`) and a per-device bearer token
  (`imsg-bridge token new|list|revoke`; only SHA-256 hashes are stored,
  a revoke applies at once, failed attempts wait 1 s, an access log
  records connections without message content). Chats, paged history,
  search, sending text and files (uploads up to 100 MiB, deleted after the
  send), reactions, edits, unsends, typing, read receipts, pins, handle
  lookups, shared profiles, SMS forwarding state, two-factor codes and the
  host's vCard contacts; attachments, contact photos, group photos and
  backgrounds are streamed with Range / ETag support, and only from inside
  the daemon's state directory (symlinks resolved). All nine daemon signals
  arrive on `GET /v1/events` as JSON frames in the daemon's order, plus
  `daemon` lost / connected when the daemon goes away or comes back.
  Login, logout, shutdown, re-registration, enabling SMS forwarding and the
  import / purge maintenance calls are deliberately not exposed. New
  systemd user unit `packaging/systemd/imsg-bridge.service` (not enabled
  by the Arch package).

* **New: `imsg-app`, a portable desktop client** (Windows and Linux;
  [docs/PORTABLE-WINDOWS.md](docs/PORTABLE-WINDOWS.md)) that talks to
  `imsg-bridge` over the tailnet and runs from a USB stick: one static
  `imsg-app.exe` (Slint, software renderer, embedded Noto Sans; imports
  only Windows system DLLs), built with `tools/windows/build-portable.sh`
  into `dist/windows/portable/imsg-portable-<version>.zip`. With a file
  named `portable` (or `imsg-app.toml`) next to the exe, settings, the
  encrypted pairing (`secrets.bin`: argon2id + AES-256-GCM under a
  passphrase asked at every start), cache and optional logs all stay in
  that folder; otherwise `%LOCALAPPDATA%\imsg-app` / `~/.config/imsg-app`.
  First start pairs with the `imsg+bridge://…#token` string from
  `imsg-bridge token new`. Chat list (pins first, names from the host's
  address book, then shared names; unread dots, previews, group and
  contact photos, search), bubble transcript (iMessage blue / SMS green,
  sender names in groups, time headers, delivery state, edited / unsent /
  unverified marks, reactions, reply quotes, link cards, inline JPEG / PNG /
  GIF / WebP pictures, other files with Open / Save…, older pages on
  scroll), composer (Enter sends, Shift+Enter new line, attach, typing
  indicator both ways), new message to numbers, addresses or contacts,
  two-factor code prompt, read receipts while the chat is on screen, tray
  balloon notifications (sender only by default) and taskbar flashing,
  live updates with reconnect and resync, and settings (text size S / M /
  L, notifications, bridge URL, re-pair, passphrase, clear cache, sign
  out, colours). Looks like kmessages: light and dark themes that follow
  the Windows light/dark setting (or `theme = "light"` / `"dark"`), body
  text ≥ 7:1 outside the bubbles, kmessages' bubble colours and tails,
  round avatars with stable per-contact tints, "Pinned" / "Conversations"
  sections, link cards with preview pictures, typing bubbles, a pill
  composer and a "Connected as …" status footer. The typed client
  library behind it is the new crate `imsg-remote`.
* `imsg-tui` now uses ratatui 0.30 and `ratatui-textarea` 0.9 (the
  successor of `tui-textarea`): ratatui 0.29 pinned a `unicode-width`
  that the Slint toolkit cannot share. No visible change.

## 0.1.14 (2026-10-21)

* **New: `imsg-tui`, a terminal app.** The Mac-only
  [imessage-cli](https://github.com/thescruggs/imessage-cli) terminal
  client, ported to Linux on top of `imessaged`: the same two-pane layout
  and keys (chat list, bubble transcript, composer; `j`/`k`, `/` filter,
  `Ctrl+N` new message with a contact picker, `Ctrl+E` emoji picker and
  `:shortcode:` expansion, `Ctrl+F` attach, `Ctrl+S` search, `o` / `s` /
  `y` open / save / copy), now over D-Bus instead of HTTP: chats, paged
  history, sending text and files, search and attachment downloads are
  daemon calls, and new messages, delivery / read state, reactions,
  edits, unsends, chat changes and typing arrive live from the daemon's
  signals (reconnecting with backoff if the bus goes away). What the Mac
  version could not do: `r` reacts with a tapback or any emoji (again to
  remove), `R` replies inline, SMS bubbles are green per message, link
  previews show as cards, pinned chats sit on top, opening a chat sends a
  read receipt and typing is shown both ways. Contact names come from the
  same vCard folder as kmessages (`~/.local/share/kpeoplevcard`, filled
  by `imsg sync-mac`; `--contacts-dir` / `IMSG_CONTACTS_DIR` for others),
  then from the name a person shared, then the bare address. Attachments
  open with `xdg-open`; copying uses `wl-copy` / `xclip` / `xsel` or the
  terminal's OSC 52. Docs: [docs/TUI.md](docs/TUI.md). The one-shot
  `--list` / `--to` flags of the Mac version are not carried over: that
  is what `imsg` is for.
* **Windows port, first steps** ([docs/WINDOWS-PLAN.md](docs/WINDOWS-PLAN.md),
  phases W0 and W1; nothing runs end to end on Windows yet). The whole
  workspace now compiles for `x86_64-pc-windows-msvc`
  (`tools/windows/xcargo.sh` cross-checks it from Linux with cargo-xwin;
  a GitHub Actions workflow builds and tests it on `windows-latest`). New
  `imessage_common::platform` module for what differs: owner-only files
  (mode 0600 / 0700 on Linux as before; the per-user `%LOCALAPPDATA%` ACL
  on Windows), the shell that runs `anisette_command` (`sh -c`; `cmd.exe
  /c` on Windows), opening files and links and the clipboard for
  `imsg-tui`, and DPAPI. On Windows all paths live under
  `%LOCALAPPDATA%`, the state key is a DPAPI-wrapped `state.key.dpapi`
  (there is no Secret Service), `imsg doctor` reports that autostart is
  not set up yet instead of asking systemd, and the daemon stops on
  Ctrl+C, console close, logoff and shutdown. The NAC emulator produces
  the same 338-byte request on Windows (checked under wine). No change on
  Linux.
* **Windows: clients reach the daemon, and a first real run is set up**
  ([docs/WINDOWS-PLAN.md](docs/WINDOWS-PLAN.md), W2 and W3). Windows has no
  session bus, so there `imessaged` serves the same API peer-to-peer: each
  client gets its own D-Bus connection on 127.0.0.1, authenticated by a
  random nonce in the user's state directory (`bus-nonce`; the address is
  in `bus-address`), every signal goes to every client, and a second
  daemon on the same state directory refuses to start. `imsg` and
  `imsg-tui` find it on their own and reconnect after a daemon restart
  (`IMESSAGED_TRANSPORT=p2p` / `imessaged --transport p2p` selects this on
  Linux too; the tests use it). New **`imsg setup`** downloads and
  verifies Apple's `IMDAppleServices` and `cert-1.0.plist` like
  `tools/bootstrap.sh` (or `--from <dir>` copies them), and **`imsg
  service install|uninstall|status|start|stop`** manages a per-user logon
  task on Windows (`systemctl --user` on Linux). On Windows the release
  daemon has no console window and logs to
  `%LOCALAPPDATA%\imessaged\logs\imessaged.log`, `~/` in
  `anisette_command` is expanded for cmd.exe (the Linux `ssh -F
  ~/.ssh/config ...` line works unchanged), and `imsg doctor` checks the
  logon task and gives Windows ssh / agent hints. No change on Linux.
* **Refactor: `imsg-client` crate.** The D-Bus proxy and typed client
  that `imsg` had in `client.rs` are now a small library crate shared by
  `imsg` and `imsg-tui` (no behaviour change for `imsg`).
* **kmessages: no read receipts while you are away.** With the window
  left open and active on a conversation, new messages there used to be
  marked read at once, without a notification, even with nobody at the
  computer. Now, after a minute without keyboard or mouse input (KIdleTime;
  Settings → General → "Treat me as away after", "Never" for the old
  behaviour), they are notified and stay unread until you are back; your
  first input then marks the open chat read. New dependency: KF6 IdleTime
  (`kidletime` on Arch).
* **kmessages: unread count on the task manager.** Plasma's task manager
  shows the number of unread messages on the Messages entry (Unity
  LauncherEntry D-Bus API; off with Settings → General → "Unread count on
  the task manager").

## 0.1.13 (2026-10-18)

* **kmessages: pick recipients with the keyboard.** On the new-message
  page Up / Down move a highlight over the suggestions (contacts, then
  conversations; wrapping, scrolled into view, the first one highlighted
  as you type, staying on the same row while suggestions update, a
  moving mouse moves it too), Enter adds the highlighted address or opens
  the highlighted group and falls back to what you typed (a complete
  address typed is added as typed; suggestions list the address you typed
  first), Escape clears the field and goes back when it is already empty.
* **kmessages: emoji suggestions while typing.** Type `snake` (or
  `:snake:`) and 🐍 is offered above the text field, as on macOS: Tab
  replaces the word with the highlighted emoji (and a space), Left / Right
  pick another (then Enter inserts it too), Escape hides them for that
  word, a click inserts one; emoji you use rank first. Enter on a plain
  word still sends; after `:snake:` it inserts. Plain words only offer
  emoji whose name or keyword starts with them. The emoji picker gets a
  search field. On by default; Settings → "Suggest emoji while typing".
  English keywords from Unicode CLDR 48 / Emoji 17.0, bundled (Unicode
  License v3; `tools/gen-emoji-keywords.py` regenerates them).
* **Link previews (as Messages).** A link someone sends with a preview
  now arrives as a card (title, site, image or icon) instead of plain
  text, and a message that was only a preview no longer shows "app
  message". When you send an iMessage with a link, the daemon fetches the
  page first (5 s at most; Open Graph / Twitter card / `<title>`, the
  site icon and image) and sends the preview with the text, so the other
  side's iPhone or Mac shows the same card; on any failure (also when
  the preview itself cannot be sent) the text goes out alone. Pages on
  private addresses are never fetched, also when a public-looking name
  resolves to one. Text messages (SMS) get no preview. Privacy: the daemon
  contacts the linked site when *you send* a link, never when you
  receive one; turn it off with `link_previews = false` (or
  `--no-link-previews`). New `link` message part on D-Bus (the image and
  icon are ordinary attachments); `imsg messages` prints
  `[link: <title> — <site>]`; `imsg import-mac` brings back the cards of
  imported history. In kmessages the card sits under the text (or
  replaces a bare URL), opens the link on click, shows the URL on hover
  and has Copy Link in the message menu; the chat list shows the title
  for a link-only message.
* **Pinned conversations (daemon and CLI).** Chats can be pinned to the
  top of the chat list, locally (like Messages' pins; not synced to
  Apple): `imsg chat CHAT --pin [--position N]` / `--unpin` (pinning a
  pinned chat without a position keeps its place); `imsg chats`
  marks pinned chats with 📌. New D-Bus `SetChatPinned` and
  `ReorderPins`; `Chat` JSON gains `pinned` and `pin_order`
  (`ChatUpdated` when they change); store schema 6.
* **kmessages: pinned conversations and a "Sync from Mac" button.**
  Pinned chats stay at the top of the list under a "Pinned" header, in
  pin order (new messages do not move them out), with a small pin mark;
  right-click a chat (press and hold on touch) or use its details page to
  Pin / Unpin. The new Sync from Mac toolbar button (and tray menu entry)
  runs `imsg sync-mac --json` and reports the result ("Synced from
  mac.local: 312 contacts (4 updated), 3 pins", or the error) in a passive
  notification (clicking the busy button stops a sync); the tooltip
  shows the last sync. Settings → Sync from Mac
  sets the Mac (default: the daemon's `mac_host`) and, for development
  builds, the `imsg` program (`KMESSAGES_IMSG` overrides it).
* **`imsg sync-mac`: contacts and pins from your Mac in one go.** One ssh
  connection copies the Mac's contacts (the same `mac-<uid>.vcf` vCards
  with photos as `tools/mac-contacts-export.sh`, now rewriting only the
  files that changed) and its pinned conversations (mapped to your chats;
  the Mac's pins come first, pins you set here are kept, and ones the Mac
  unpinned since the last sync are unpinned, unless a Mac pin cannot be
  mapped this time), and with `--backgrounds`
  the chats' transcript backgrounds. `--contacts` / `--pins` pick parts,
  `--dry-run` changes nothing, `--json` prints a summary (or
  `{"host", "error"}` when it fails early).
  `tools/mac-contacts-export.sh` now runs `imsg sync-mac --contacts`
  (or, without imsg, the same exporter directly).
* **New daemon setting `mac_host`** (`--mac-host`, `IMESSAGED_MAC_HOST`):
  the Mac `imsg sync-mac` uses when no host is given, reported as
  `GetStatus.mac_host` and in `imsg status`. `imsg doctor` suggests the
  host your ssh `anisette_command` reaches when it is unset.

## 0.1.12 (2026-10-17)

* **Your phone number is registered too (fixes Text Message Forwarding).**
  The vendored rustpush patch dropped the `tel:` handle Apple offers
  (the number your iPhone linked to the account), so this device was
  registered for its email addresses only and the iPhone, which addresses
  forwarded texts to the number, never had a key for it: `imsg sms enable`
  stayed `requested` with the device switched on in the iPhone's settings.
  The daemon now registers every handle Apple offers, as a Mac does (and
  falls back to the emails alone if Apple refuses the number, status 6001).
  `imsg status` lists the number under `handles`; messages still go out
  from an email address unless `sender_handle` names the number. New
  D-Bus `Reregister` / `imsg register` re-register on demand so the new
  handle is picked up without waiting for the renewal.
* **kmessages: scrolling up no longer jumps back to the newest message.**
  The transcript only noticed a scroll away from the bottom when a
  touch flick ended; wheel, scroll-bar and keyboard scrolling (the
  desktop style sets the position directly) left it "pinned", so the
  first content-height change while reading history (delegates
  appearing, an older page landing, the typing bubble) snapped the view
  back down. The pin now follows the scroll position itself and comes
  back once the view reaches the newest message again.
* **Text messages through your iPhone** (Text Message Forwarding, like a
  Mac): `imsg sms enable` / kmessages Settings → Text Message Forwarding
  asks the iPhone to relay SMS / MMS / RCS; turn this computer on under the
  iPhone's Settings > Messages > Text Message Forwarding. Relayed texts
  are stored with `service: "sms"` in the same chat as iMessages with that
  number (green bubbles in kmessages, `[SMS]` in `imsg messages`); texts
  sent from the iPhone itself are yours. Sending to a number that is not
  on iMessage goes out as a text automatically; `imsg send --sms` /
  `SendTextAs` force it. New config `sms_relay_number` (default: the
  first phone number in `other_handles`), D-Bus `EnableSmsForwarding`,
  `GetSmsForwarding`, `SendTextAs`, `SendFileAs`, signal
  `SmsForwardingChanged`, `GetStatus.sms`; store schema 5.

## 0.1.11 (2026-10-17)

* **APNs liveness watchdog.** Rustpush acknowledges every push
  notification on its own, so a message the receive loop never handles
  is lost for good. Each inbound message now has a 120 s handling
  budget (a stuck one is logged and skipped), and a watchdog forces an
  APNs reconnect when the daemon is connected but has seen no traffic
  for three keep-alive intervals. `receive loop running`, `APNs pong`
  and `APNs notification` lines at debug make the loop visible.
  `IMESSAGED_PROFILES_FORCE_REFRESH=1` re-fetches the iCloud tokens
  on the next start (debugging aid).
* `imsg import-mac HOST --backgrounds [--chat X]... [--create]` pulls
  chat transcript backgrounds from a Mac's Messages cache into the
  daemon (local only; the Mac's decryption keys are never read). Chats
  the daemon does not have are skipped unless `--create` is given.

* **Shared names and photos** (Messages "Share Name and Photo"): when a
  contact shares theirs, the daemon fetches the name and photo from
  iCloud (CloudKit) and keeps them in the message store; the photo lands
  under `profiles/` in the state directory. Opening a chat refreshes
  profiles older than a day. Login now also asks Apple for the iCloud
  (MobileMe) tokens CloudKit needs; a session saved by an older version
  gets them silently once at startup with the saved credentials. If
  Apple wants a fresh sign-in for that, `imsg status` / `imsg doctor`
  say so: run `imsg login` once. Receive only: your own name and photo
  are not published yet.
* **Group photos**: a group's photo is downloaded and shown as its
  avatar.
* D-Bus: participants in Chat JSON carry `profile`, groups `icon_path`;
  new `GetHandleProfile` method and `HandleProfileUpdated` signal;
  `GetStatus` reports `profiles`. Message store schema 4.
* `imsg profile <handle>`; shared names in `imsg chats` / `imsg chat`;
  `imsg doctor` checks shared-profile access.
* kmessages: shared names and photos for handles the address book does
  not know (chat list, transcript, notifications), "Shared name" on the
  details page, group photos as group avatars.

## 0.1.10 (2026-10-17)

First public release. iMessage on Linux with your own Apple ID: a
background daemon, a command-line client and a KDE app, talking to Apple
directly. A Mac you own is needed once for its hardware identity, and
again (over ssh) whenever the daemon has to log in to Apple.

### Registration and login

* **NAC emulator** (`crates/open-absinthe`): runs Apple's own
  `IMDAppleServices` under the unicorn CPU emulator to produce the
  validation data iMessage registration needs. Apple accepts it for both
  Intel and Apple Silicon Mac identities. The Apple binary is downloaded at
  setup time and never shipped with this project.
* **One-time Mac step**: `tools/mac-hwinfo.sh` reads your Mac's hardware
  identity (including the encrypted IOKit keys on Apple Silicon) into
  `hwconfig.plist`; `imsg hwconfig import` installs it on Linux.
* **Mac-native anisette**: since 2026-10-13 Apple rejects login headers
  from public anisette servers for Mac clients. `tools/mac-anisette-install.sh`
  builds a small helper on your Mac, and the daemon asks it for headers
  over ssh (`anisette_command`), only at login and the rare silent
  re-login. If the Mac is unreachable then, the daemon keeps retrying
  without asking for your password again.
* Apple ID login with two-factor codes, IDS registration that renews on
  its own, and an encrypted state directory with the key in your keyring.

### Daemon (`imessaged`)

* Send and receive text, attachments (photos, video, files), tapbacks
  (including emoji), replies, edits, unsend, typing indicators, delivery
  and read receipts; group chats with renames and membership changes.
* SQLite message store and a D-Bus API (`org.imessage.Daemon1`) on the
  session bus; systemd user unit with D-Bus activation, sandboxed
  (`ProtectSystem=strict`, home read-only).
* **Sending address**: `sender_handle` picks the address new
  conversations start from; replies go out from the address the other
  person wrote to.
* **Your other addresses**: `other_handles` (e.g. your iPhone's number)
  marks messages you send from them as yours instead of as someone
  else's.
* **Note to self**: send to one of your own addresses and it shows up on
  your other devices.
* **Transcript backgrounds** (receive-only): backgrounds set on a chat
  from an iPhone or Mac are downloaded and shown; you can also import a
  picture as a chat's background locally.
* Hardening: bounded downloads (1 GiB attachments, 32 MiB backgrounds),
  validation of peer-supplied data before the protocol engine sees it,
  supervised receive loop that restarts after a crash, credentials
  redacted from logs.

### Command line (`imsg`)

* `login`, `status`, `chats`, `messages`, `chat`, `send`, `send-file`,
  `react`, `watch`, and more; every command has `--json` for scripts and
  stable exit codes.
* `imsg doctor` checks the whole setup: Apple files, identity, anisette
  over ssh (including that the Mac model matches the identity), daemon.
* **History import**: `imsg import-mac <mac> --days N` copies recent
  history (messages, attachments, tapbacks, group chats, SMS relayed by
  the iPhone) from the Mac's Messages database over ssh. Safe to re-run;
  imported messages arrive read and without notifications.
* `imsg store purge-invalid-chats` cleans up chats an early import keyed
  wrongly.

### KDE app (`kmessages`)

* Three-pane Kirigami UI styled after macOS Messages: chat list,
  transcript with bubbles, tapbacks, replies, link and photo previews
  (EXIF orientation honoured), typing indicator and read receipts.
* Notifications with inline reply, tray icon, notifications when the
  daemon needs you (login, 2FA, unreachable Mac).
* Send files from anywhere: file picker, drag and drop, paste.
* **Contacts**: names and photos from KPeople (vCards, KDE Connect,
  Akonadi). `tools/mac-contacts-export.sh` copies your Mac's address book
  once over ssh.
* "My other addresses" setting so messages from your iPhone's number do
  not raise notifications.
* Chat backgrounds painted behind the transcript (HEIC needs
  `kimageformats`).

### Known limitations

* A Mac you own is required: once for the hardware identity, and
  reachable over ssh whenever the daemon logs in to Apple.
* Email addresses only; your phone number cannot be registered from
  Linux, and there is no SMS.
* Transcript backgrounds are received, not sent.
* Unofficial client: Apple may suspend accounts it considers abusive. Use
  your own Mac's identity for your own account only.
* License: SSPL-1.0, inherited from rustpush.
