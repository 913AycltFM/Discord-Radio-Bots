# Discord Radio Bots

Run one or more internet radio stations in Discord voice channels with independent Discord bot accounts. Audio is delivered by FFmpeg, while optional now-playing metadata updates each bot's Discord Listening activity and voice-channel status.

The project is designed for Linux servers, including Raspberry Pi and Ubuntu Server, but can run on other systems that support Python, FFmpeg, and Discord voice connections.

## Features

- Configure **one or more radio bots**; there is no fixed four-bot limit in the application.
- Give each bot its own Discord application, token, and radio stream.
- Play direct AzuraCast or other compatible HTTP audio stream URLs through FFmpeg.
- Read now-playing information from an AzuraCast-compatible JSON API.
- Update the bot's Listening activity and voice-channel status when the track changes.
- Support for the same bot to play in multiple Discord servers at the same time, with independent voice connections and per-server playback controls.
- Slash commands: `/join`, `/leave`, `/nowplaying`, `/status`, `/reconnect`, `/help`, `/play`, `/pause`, `/volume`, and `/ping`.
- Automatically supervise voice connections and attempt to restart playback after stream playback ends or fails.
- `/leave` and `/reconnect` require Manage Server permission; `/leave` immediately acknowledges the interaction and prevents automatic reconnection until `/join` is used again.
- Per-server `/volume` control from 0% to 200%.
- Run continuously with systemd and start automatically after reboot.

> Each configured bot needs its own Discord bot application/token. Add only as many bot entries as your host and Discord server can reasonably support.

## How it works

Each object in `bots.json` starts one independent public Discord radio bot. On startup, the bot connects to the voice channel identified by its configured `channel_id`. In another Discord server, invite the bot, join the voice channel where you want the station to play, and run `/join`. The bot can serve multiple Discord servers at the same time, with a separate voice connection and independent pause, volume, and leave controls in each server. The configured `channel_id` is the channel used for automatic connection after startup.

You can configure different stations from the same radio host or stations from different providers. The application does not require AzuraCast specifically for audio playback; the stream URL must be directly playable by FFmpeg. The now-playing endpoint must return the AzuraCast-compatible JSON structure used by this project.

## Requirements

- Linux host (Ubuntu Server or Raspberry Pi Lite OS recommended)
- Python 3.10 or newer
- FFmpeg
- libopus
- A Discord server where you can add bots
- One Discord application/bot per configured station
- Direct audio stream URL for each station
- Now-playing API URL for each station (AzuraCast-compatible)

## 1. Create a Discord bot

For each station you want to broadcast:

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Create an application and add a bot.
3. Open the **Bot** page and copy/reset its token. Store it privately.
4. Under **OAuth2 → URL Generator**, select the `bot` and `applications.commands` scopes.
5. Grant the bot the permissions it needs:
   - View Channels
   - Connect
   - Speak
   - Manage Channels (only needed to update voice-channel status)
6. Use the generated invite URL to add the bot to your Discord server.

Repeat these steps for every station/bot. Never publish bot tokens or paste them into screenshots, issues, or public messages. If a token is exposed, reset it immediately in the Developer Portal.

## 2. Choose where the radio plays

On startup, the bot automatically connects to the voice channel identified by its configured `channel_id` in the server where that channel exists. In any additional Discord server, invite the bot, join the voice channel where you want the station to play, and run `/join`. Each server can have its own voice connection.

## 3. Install the project

On Ubuntu Server, Debian, or Raspberry Pi OS, install Git and clone the project:

```bash
sudo apt update
sudo apt install -y git

git clone https://github.com/913AycltFM/Discord-Radio-Bots.git ~/discord-radio
cd ~/discord-radio
chmod +x install.sh
./install.sh
```

The installer installs FFmpeg and required system packages, creates the Python virtual environment, installs Python dependencies, sets local permissions on the public placeholder `bots.json`, and installs the systemd service.

**The installer does not start the service.** Configure your private `bots.json` first using the next section, then enable and start the service. This prevents the example placeholder token from being used.

Supported distributions: Ubuntu, Debian, and Raspberry Pi OS. Python 3.10 or newer is required.

## 4. Configure your station bot(s)

**Recommended: use the interactive configuration wizard.** It hides Discord tokens while you type, validates HTTP(S) URLs, preserves existing bot entries, creates a backup before saving, and restricts `bots.json` to owner-only access:

```bash
cd ~/discord-radio
./venv/bin/python configure.py
```

Follow the prompts for each station. Choose whether to add another bot when asked. The wizard does not start the service; review your setup first, then start it using the commands below.

You can also edit the configuration manually if you prefer. Edit the starter configuration manually if you prefer:

```bash
cd ~/discord-radio
nano bots.json
```

The repository includes a public `bots.json` starter template containing fake placeholder values. Run the wizard to enter your private station configuration. **After the wizard finishes, you must add the numeric `channel_id` to each bot entry manually** (the current wizard does not prompt for this field).

| Field | Value |
| --- | --- |
| `name` | A display name for this station/bot |
| `token` | The bot token from the Discord Developer Portal |
| `stream_url` | Direct audio listener URL for the station |
| `nowplaying_url` | AzuraCast-compatible now-playing API URL |
| `status_text` | Optional fallback text when no track metadata is available |

Example entry:

```json
{
  "name": "My Radio Station",
  "token": "PASTE_YOUR_DISCORD_BOT_TOKEN",
  "stream_url": "https://radio.example.com/listen/station/discord",
  "nowplaying_url": "https://radio.example.com/api/nowplaying/station",
  "status_text": "Live radio",
  "channel_id": 123456789012345678
}
```

To add more stations, copy the complete object, add a comma between objects, and give every bot its own token and stream/API URLs. Keep the whole configuration inside the surrounding JSON array:

```json
[
  {
    "name": "Station One",
    "token": "BOT_TOKEN_ONE",
    "stream_url": "https://radio.example.com/listen/one/discord",
    "nowplaying_url": "https://radio.example.com/api/nowplaying/one",
    "status_text": "Station One",
    "channel_id": 123456789012345678
  },
  {
    "name": "Station Two",
    "token": "BOT_TOKEN_TWO",
    "stream_url": "https://radio.example.com/listen/two/discord",
    "nowplaying_url": "https://radio.example.com/api/nowplaying/two",
    "status_text": "Station Two",
    "channel_id": 234567890123456789
  }
]
```

Use the real listener and API paths supplied by your radio platform. If your AzuraCast server is on the same local network as the bot host, you may use its private LAN address for the stream URL. Do not copy another operator's private IP address or station shortcode.

Save Nano with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**. Protect the private configuration:

```bash
chmod 600 ~/discord-radio/bots.json
```

**Important:** The repository’s committed `bots.json` contains placeholders only. The configuration wizard replaces it locally with your real credentials and sets permissions to `600`. Never commit your edited local `bots.json`, and never publish real tokens. The repository’s `.gitignore` prevents accidental local changes from being staged.

After saving the configuration, start the service installed by `install.sh`:

```bash
sudo systemctl enable --now discord-radio.service
sudo systemctl status discord-radio.service --no-pager
```

## 5. Test the bots

Run the application manually first:

```bash
cd ~/discord-radio
./venv/bin/python main.py
```

Check the terminal for each bot logging in and connecting to its configured `channel_id`. In additional servers, join the desired voice channel and run `/join`. Test the slash commands in Discord:

- `/join` — join the voice channel you are currently in and start the configured radio stream. Use this in each additional server.
- `/leave` — leave the voice channel in this server (Manage Server permission required).
- `/nowplaying` — show the current track.
- `/status` — check this server's voice connection and playback.
- `/reconnect` — reconnect the bot (Manage Server permission required).
- `/help` — list available commands.
- `/play` — start or resume playback.
- `/pause` — pause audio while remaining in the channel.
- `/volume` — set the per-server volume from 0 to 200 percent. Higher levels may cause distortion depending on the source audio.
- `/ping` — show Discord gateway latency.

Stop the manual test with **Ctrl+C** before installing the system service.

## 6. Set up and verify Discord voice audio

A successful bot login does not by itself mean audio is reaching a Discord voice channel. The voice connection, Discord's current voice protocol, Opus encoding, FFmpeg, and the radio stream must all work together.

### Reproducing the working audio setup (Ubuntu/Raspberry Pi)

This is the end-to-end order used to bring the station bots online and confirm that Discord voice audio works. Complete the steps in order; do not begin by repeatedly restarting the service.

1. **Install the system audio libraries and tools.** The project installer normally does this for you. If you need to verify/install them manually:

   ```bash
   sudo apt update
   sudo apt install -y ffmpeg libopus0 python3 python3-venv python3-dev build-essential
   ffmpeg -version
   ldconfig -p | grep libopus
   ```

2. **Install the bot project and Python dependencies.** Follow Sections 3 and 4 above, then use the tested voice-library versions from the working deployment:

   ```bash
   cd ~/discord-radio
   ./venv/bin/python -m pip install "discord.py[voice]==2.7.1" "davey==0.1.7"
   ```

   The project also requires the packages in `requirements.txt`. The tested combination was discord.py `2.7.1`, davey `0.1.7`, and system libopus `1.4`. Keep these voice dependencies compatible; do not upgrade them just to troubleshoot a different problem.

3. **Create each Discord bot and configure its station.** Create a separate Discord application/token for each bot, invite it with the `bot` and `applications.commands` scopes, and grant View Channel, Connect, and Speak. Run `./venv/bin/python configure.py`, then add the correct numeric `channel_id` to every bot object in `bots.json`. Keep tokens and stream URLs private.

4. **Test each station's source stream before involving Discord.** Run this on the bot host, replacing the placeholder with that station's own `stream_url`:

   ```bash
   ffmpeg -hide_banner -i "YOUR_STREAM_URL" -t 10 -f null -
   ```

   FFmpeg should open the stream and process the 10-second test. If it cannot, fix the stream URL, network access, or radio source first. This test does not test Discord voice.

5. **Confirm that Python can load Opus.** The bot needs Opus to encode PCM audio for Discord. Run:

   ```bash
   cd ~/discord-radio
   ./venv/bin/python -c "import discord; discord.opus.load_opus('libopus.so.0'); print('discord.py:', discord.__version__); print('Opus loaded:', discord.opus.is_loaded())"
   ```

   The final line should say `Opus loaded: True`. If loading fails, check that `libopus0` is installed and that `ldconfig -p | grep libopus` lists the library.

6. **Run the bots in the foreground for the first voice test.** Start the program and watch its output:

   ```bash
   cd ~/discord-radio
   ./venv/bin/python main.py
   ```

   For each bot, look for the Opus-loaded message, successful login, slash-command sync, connection to the configured voice channel, and `Radio stream playback started`. If a bot logs in but voice fails, inspect the DAVE/voice websocket error before changing packages. Stop the foreground test with Ctrl+C when finished.

7. **Enable the system service and verify all bots.** Once the foreground test succeeds:

   ```bash
   sudo systemctl enable --now discord-radio.service
   sudo systemctl status discord-radio.service --no-pager
   sudo journalctl -u discord-radio.service -n 100 --no-pager
   ```

8. **Test actual sound in Discord.** Confirm the bot is in the expected voice channel, run `/status`, and listen from a Discord client. If it is connected but not playing, try `/play` once. In an additional server, join the target voice channel and run `/join`. Ask another listener to test if the bot reports playing but you hear silence.

If any step fails, stop at that step and use the troubleshooting procedure below. A successful source-stream test, an Opus-loaded message, and a Discord voice connection are separate checks; all three must pass for listeners to hear audio.

### A. Configure the voice channel ID

Each bot entry must include a numeric `channel_id`. This is the ID of the Discord voice channel where that bot should automatically connect after startup.

1. In Discord, enable **User Settings → Advanced → Developer Mode**.
2. Right-click (or long-press) the target voice channel and choose **Copy Channel ID**.
3. Add the ID as a number (not a quoted string) to that bot's object in `bots.json`:

```json
"channel_id": 123456789012345678
```

Use the correct channel ID for each bot. The bot also needs access to that channel with **View Channel**, **Connect**, and **Speak** permissions.

### B. Install and verify the audio components

The project installer installs FFmpeg and the system Opus library, then installs the Python dependencies from `requirements.txt`:

```bash
sudo apt update
sudo apt install -y ffmpeg libopus0
ffmpeg -version
ldconfig -p | grep libopus
```

The Python bot loads `libopus.so.0` at startup. It logs **Opus audio encoder loaded** when successful and stops with an error if the library cannot be loaded.

The project uses `discord.py[voice]` for Discord voice support and `davey` for Discord's DAVE voice-encryption protocol compatibility. The working deployment we validated used:

| Component | Validated version |
|---|---:|
| discord.py | `2.7.1` |
| davey | `0.1.7` |
| libopus | `1.4` |

These are the versions from the tested deployment, not a promise that every operating system ships the same versions. Check the versions actually installed in your virtual environment:

```bash
./venv/bin/python -c "import discord, importlib.metadata as m; print('discord.py:', discord.__version__); print('davey:', m.version('davey')); discord.opus.load_opus('libopus.so.0'); print('Opus loaded:', discord.opus.is_loaded())"
```

### C. Start and verify the voice connection

Start the bot service after the configuration and dependencies are ready:

```bash
sudo systemctl enable --now discord-radio.service
sudo systemctl status discord-radio.service --no-pager
```

Inspect the startup and voice logs:

```bash
sudo journalctl -u discord-radio.service -n 100 --no-pager
```

Look for messages showing:
- **Opus audio encoder loaded**
- The bot logged in successfully.
- Slash commands synced.
- The bot connected to the configured voice channel.
- **Radio stream playback started**

The project uses FFmpeg reconnect options for HTTP audio streams and supervises voice connections, checking them periodically. If playback ends or errors, it attempts to restart the stream.

### D. Test from Discord

1. Confirm the bot appears in the intended voice channel.
2. Run `/status` in that server. It should report **Voice: connected; stream: playing**.
3. Run `/nowplaying` to check the metadata response.
4. Listen from a Discord client and verify that audio is actually audible.
5. In another server, join the desired voice channel and run `/join` to start that bot there too.

**Important:** `/status` reports the bot's connection and playback state; it cannot confirm that a listener's device is outputting sound. Check Discord's output device, server mute state, and client volume if the bot reports playback but you hear nothing.

### E. DAVE and voice protocol troubleshooting

Discord voice uses a negotiated voice protocol and encryption. If a bot logs in but cannot establish or maintain voice, inspect the voice websocket and DAVE-related errors in the logs. Keep the installed `discord.py[voice]` and `davey` dependencies compatible; do not randomly replace DAVE, Opus, or FFmpeg versions on a working server. The tested deployment used `discord.py 2.7.1` with `davey 0.1.7`.

### The actual silent-audio diagnosis and fix we worked through

This is the important distinction we found while bringing the four station bots online: **a bot can join a Discord voice channel and FFmpeg can be running while Discord still receives no audible audio.** We initially had all four bots connected, with FFmpeg processes reading their station streams, but no sound was heard.

1. **Confirm the symptom in Discord.** We checked the bots while they were in their voice channels. A successful login or a visible voice connection was not enough to call playback fixed; we tested whether a listener could actually hear the stream.

2. **Check the service and per-station FFmpeg processes.** We used:

   ```bash
   systemctl is-active discord-radio.service
   sudo systemctl status discord-radio.service --no-pager
   sudo journalctl -u discord-radio.service -n 100 --no-pager
   ```

   The service was active and FFmpeg processes existed for the main station and the HD station bots. This showed that the service had launched the stream processes, but it did not prove Discord voice encryption and audio delivery were working.

3. **Inspect the voice/DAVE diagnostics instead of repeatedly restarting.** We filtered the logs for voice connection, DAVE, Opus, playback, and errors:

   ```bash
   sudo journalctl -u discord-radio.service --since "2 minutes ago" --no-pager -l | grep -Ei 'DAVE|voice|opus|FFmpeg|playback|connected|error|exception|traceback'
   ```

   In the silent state, the diagnostic output showed that DAVE sessions existed but were not ready to encrypt: `session_ready=False`, `session_can_encrypt=False`, and `connection_can_encrypt=False`. That explained why seeing a connected bot and a running FFmpeg process did not mean audio could be delivered through Discord's voice connection.

4. **Check the installed voice-library versions.** We inspected the actual virtual environment rather than relying on the system Python:

   ```bash
   cd ~/discord-radio
   ./venv/bin/python - <<'PY'
   import discord
   import importlib.metadata as metadata

   print("discord.py:", discord.__version__)
   print("davey:", metadata.version("davey"))
   print("Opus loaded:", discord.opus.is_loaded())
   PY
   ```

   During the investigation, the environment had discord.py `2.7.1` and davey `0.2.0`. The working combination we settled on was discord.py `2.7.1` with davey `0.1.7`. The dependency range in this repository intentionally keeps davey below `0.2`; do not upgrade it to `0.2.0` for this tested setup.

5. **Use the compatible DAVE dependency.** In the project's virtual environment, the version used for the working deployment is installed with:

   ```bash
   cd ~/discord-radio
   ./venv/bin/python -m pip install --force-reinstall "discord.py[voice]==2.7.1" "davey==0.1.7"
   ./venv/bin/python -m pip check
   ```

   `pip check` should finish without reporting broken requirements. Do not run a package upgrade that replaces the tested DAVE version with `0.2.0`.

6. **Verify Opus is loaded by the bot.** The bot source explicitly loads the system Opus library before starting:

   ```python
   discord.opus.load_opus("libopus.so.0")
   if not discord.opus.is_loaded():
       raise RuntimeError("Opus is required for PCM Discord voice playback but could not be loaded.")
   ```

   It also logs `Opus audio encoder loaded.` at startup. The tested host had FFmpeg installed and libopus `1.4` available as `libopus.so.0`.

7. **Verify the audio source and playback path.** The bot uses FFmpeg to read the station's HTTP stream as PCM, wraps it in a Discord volume transformer, and sends it to the voice client. The relevant implementation uses:

   ```python
   FFMPEG_OPTIONS = {
       "before_options": "-reconnect 1 -reconnect_streamed 1 -reconnect_delay_max 5",
       "options": "-vn",
   }

   pcm_source = discord.FFmpegPCMAudio(self.stream_url, **FFMPEG_OPTIONS)
   source = discord.PCMVolumeTransformer(
       pcm_source,
       volume=self.guild_volumes.get(guild_id, 1.0),
   )
   voice_client.play(source, after=after_playback)
   ```

   The playback callback logs errors and schedules a stream restart after a short delay if the voice connection remains active. The connection supervisor checks voice connections periodically.

8. **Restart the service only after the compatible packages and code are in place.** We restarted the systemd service so all station bot processes loaded the corrected environment:

   ```bash
   sudo systemctl restart discord-radio.service
   systemctl is-active discord-radio.service
   sudo journalctl -u discord-radio.service --since "2 minutes ago" --no-pager -l | grep -Ei 'Opus|Synced|Connected in guild|playback started|Playback error|DAVE|voice|error|exception'
   ```

   A service restart affects every bot managed by this one service. Check the output for successful login, slash-command sync, voice connection, and `Radio stream playback started` for each bot.

9. **Perform the final real-world audio test.** We confirmed the station bots were connected and actually heard the audio playing in the Discord voice channels. This final listening test was the proof of success; process status and `/status` alone are not enough.

The successful deployment had four station bots running: 91.3 Ayclt FM, HD2, HD3, and HD4. If you repeat this procedure on another host, treat the exact versions above as the known-working combination from this deployment, not a guarantee that unrelated future library releases will behave the same way.

## 7. Start the systemd service

The installer has already created the systemd unit. After you have configured and manually tested your bots, enable the service and start it:

```bash
sudo systemctl enable --now discord-radio.service
sudo systemctl status discord-radio.service --no-pager
```

## Update the installation

From the project directory, run:

```bash
./update.sh
```

The updater fetches the latest `main` branch, installs the Python packages listed in `requirements.txt`, and checks the Python files for syntax errors. It refuses to proceed if Git detects tracked local changes. **Important:** `bots.json` is a tracked starter-template file, so editing it with real credentials makes it a tracked local change and the updater will stop rather than update. Before updating, make a secure backup of `bots.json`, restore the repository copy with `git restore bots.json`, run `./update.sh`, then restore your private configuration from the backup and run `chmod 600 bots.json`. Never upload or commit the backup. If the service was already running, the updater restarts it after a successful update; if it was stopped, it leaves it stopped.

## 8. Service commands

Check service status:

```bash
sudo systemctl status discord-radio.service --no-pager
```

Follow live logs:

```bash
sudo journalctl -u discord-radio.service -f
```

Restart all configured bots:

```bash
sudo systemctl restart discord-radio.service
```

Stop all bots:

```bash
sudo systemctl stop discord-radio.service
```

Start all bots:

```bash
sudo systemctl start discord-radio.service
```

## 9. Troubleshooting

### Bot does not log in
- Check the bot token in the private `bots.json`.
- Confirm the bot was invited to the Discord server.
- Review the service logs for authentication or configuration errors.

### Bot does not join its configured voice channel
- Confirm `channel_id` is present in that bot's configuration and is a numeric channel ID.
- Confirm the channel belongs to a server where the bot is installed.
- Grant **View Channel**, **Connect**, and **Speak** permissions.
- Check logs for channel lookup failures or Discord voice connection errors.

### Step-by-step: no audio is playing

Work through these checks in order. They help identify whether the problem is the radio stream, FFmpeg, the bot's Discord voice connection, or the listener's Discord client. **Do not restart the shared service as the first step**; that interrupts every bot managed by it.

#### Step 1 — Check the bot in Discord

Run `/status` in the server where the station should be playing.

- **Disconnected:** go to Step 5.
- **Connected, but not playing:** run `/play` once. If it still does not play, continue to Step 2.
- **Connected and playing, but silent:** continue to Step 2.

Remember: `/status` reports the bot's connection and playback state. It cannot confirm that audio is actually reaching a listener's speakers.

#### Step 2 — Test the radio stream with FFmpeg

On the Ubuntu/Linux host, test the affected station's direct audio stream URL:

```bash
ffmpeg -hide_banner -i "YOUR_STREAM_URL" -t 10 -f null -
```

Replace `YOUR_STREAM_URL` with that station's configured `stream_url`. Keep the URL private; do not paste credential-bearing or private stream URLs into public issues or chat.

- If FFmpeg reads audio and processes the 10-second test, the source stream is reachable from the bot host.
- If FFmpeg reports a connection, HTTP, timeout, or input error, check the station URL and whether the radio stream is online.
- If FFmpeg cannot be found, install it with `sudo apt install -y ffmpeg`.

A successful FFmpeg test checks the source stream only; it does not test Discord voice playback.

#### Step 3 — Check FFmpeg, Opus, and Python dependencies

Run:

```bash
ffmpeg -version
ldconfig -p | grep libopus
cd ~/discord-radio
./venv/bin/python -c "import discord, importlib.metadata as m; print('discord.py:', discord.__version__); print('davey:', m.version('davey')); discord.opus.load_opus('libopus.so.0'); print('Opus loaded:', discord.opus.is_loaded())"
```

Confirm that FFmpeg and `libopus.so.0` are installed and that the Python check reports the expected packages and `Opus loaded: True`. The deployment tested for this project used discord.py `2.7.1`, davey `0.1.7`, and libopus `1.4`. Do not randomly upgrade or replace working voice dependencies.

#### Step 4 — Read the service logs for the actual failure

Run:

```bash
sudo journalctl -u discord-radio.service -n 150 --no-pager
```

Look around the time the audio stopped. Check for:

- FFmpeg input, HTTP, timeout, or broken-pipe errors.
- `Playback error` or stream restart messages.
- Opus loading errors.
- DAVE or voice websocket negotiation/encryption errors.
- Discord voice connection failures or repeated disconnects.

A broken-pipe message during a service shutdown/restart can be caused by the old FFmpeg process being stopped; by itself, it does not prove the live stream is broken.

#### Step 5 — If the bot is disconnected

1. Confirm the bot is still in the Discord server.
2. Confirm its configured `channel_id` is the correct numeric voice-channel ID.
3. Confirm it has **View Channel**, **Connect**, and **Speak** permissions in that channel.
4. If joining from an additional server, join the target voice channel and run `/join`.
5. Check the logs again for channel lookup, permissions, DAVE, or voice connection errors.

#### Step 6 — If the bot says it is playing but listeners hear silence

1. Check that the listener is connected to the same voice channel as the bot.
2. Check the Discord output device and the device's system volume.
3. Check the user's Discord output volume and make sure the bot is not server-muted or deafened.
4. Ask another listener to test. If another listener hears audio, the issue is likely local to the first listener's Discord client or device.
5. If nobody hears audio, compare the FFmpeg test and service logs from Steps 2–4.

### If only one station bot has stopped playing

1. Run `/status` for the affected bot.
2. Test only that station's `stream_url` using Step 2.
3. Compare its logs and stream endpoint with a station bot that is still working.
4. Check that station's AzuraCast/stream source and its individual configuration.
5. Avoid restarting the shared service unless the evidence points to a process-wide problem.

### If all station bots have stopped playing

1. Check the service: `sudo systemctl status discord-radio.service --no-pager`.
2. Read the service logs using Step 4.
3. Check host network connectivity and whether the radio stream host is reachable.
4. Check whether FFmpeg, Opus, or Python dependencies were recently changed.
5. If the service is failed or a process-wide fault is confirmed, restart only after reviewing the logs:

```bash
sudo systemctl restart discord-radio.service
sudo systemctl status discord-radio.service --no-pager
```

This restarts **all** configured bots managed by the service. Afterward, verify each bot with `/status` and confirm that audio is audible in Discord.

### Now-playing does not update
- Verify the API URL is reachable and returns an AzuraCast-compatible `now_playing.song` object. Audio playback can still work when metadata lookup fails.

### Voice-channel status does not update
- Grant **Manage Channels** permission. Audio playback can work without this permission.

### Slash commands are missing
- Check the bot invite scopes (`bot` and `applications.commands`) and allow time for Discord to publish newly synced global commands.

### Review logs before restarting
```bash
sudo journalctl -u discord-radio.service -n 100 --no-pager
```

Restarting `discord-radio.service` interrupts every bot managed by that service. Restart only after checking the affected bot and its stream.

### A token was exposed
- Reset it in the Discord Developer Portal and update your private `bots.json`.

## Security

- Never commit `bots.json`, real Discord tokens, or private credentials.
- Keep the public `bots.json` filled only with clearly fake placeholder values.
- Use `chmod 600 bots.json` to restrict local access.
- Avoid sharing logs that contain private stream URLs or credentials.
- Grant each bot only the Discord permissions it needs.

## Contributing

Issues and pull requests are welcome. When reporting a problem, include the operating system, Python version, relevant error messages, and sanitized configuration structure. **Remove bot tokens, private IP addresses, and credential-bearing URLs before posting.**

---

Created and maintained by [913AycltFM](https://github.com/913AycltFM).
