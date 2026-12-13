<h1>Chaotic Music Bot — Documentation</h1>
<p>Welcome to the official documentation for <strong>Lightweight-Discord-MusicBot</strong> (<code>Chaotic Music Bot</code>), a low-memory Node.js Discord music bot built on <code>discord.js</code> v14 and <code>@discordjs/voice</code> (with DAVE end-to-end voice encryption). It streams audio directly into voice channels without Lavalink, external databases, or API keys.</p>

<hr>

<h2>Core Architecture</h2>
<ul>
  <li><strong>Zero-Lavalink Pipeline:</strong> Spawns <code>yt-dlp</code> piped directly into <code>ffmpeg-static</code> and <code>opusscript</code>—no Java runtime or disk downloads required.</li>
  <li><strong>API-Less Metadata &amp; Search:</strong> Resolves YouTube tracks, playlists, and public <code>open.spotify.com</code> links without needing Spotify or YouTube Developer API keys.</li>
  <li><strong>VPS-Resilient Streaming:</strong> Features a 3-stage fallback system with a YouTube <code>429</code> cooldown circuit breaker, SoundCloud mirroring, and optional <code>cookies.txt</code> + PO-Token plugin support.</li>
  <li><strong>JSON Persistence:</strong> Stores per-server settings (<code>24/7</code>, <code>autoplay</code>, top charts) in <code>data/guilds.json</code> and personal liked tracks in <code>data/users.json</code>.</li>
  <li><strong>Self-Cleaning UI:</strong> Displays high-resolution track artwork inside interactive embeds and automatically deletes stale cards and expired confirmations to keep text channels clutter-free.</li>
</ul>

<hr>

<h2>Quick Start</h2>

<h3>1. Prerequisites</h3>
<ul>
  <li><strong>Node.js v22.12.0+</strong> (required for Discord's DAVE voice encryption protocol)</li>
  <li>A Discord Bot Token &amp; Client ID from the <a href="https://discord.com/developers/applications">Discord Developer Portal</a></li>
  <li>Bot permissions: <code>Connect</code>, <code>Speak</code>, <code>Send Messages</code>, <code>Embed Links</code>, <code>Manage Messages</code>, and <code>Set Voice Channel Status</code></li>
</ul>

<h3>2. One-Click Installation</h3>
<ul>
  <li>
    <strong>Linux / Ubuntu / Debian VPS:</strong>
    <pre><code class="language-bash">git clone https://github.com/dassayanhya/Lightweight-Discord-MusicBot.git
cd Lightweight-Discord-MusicBot
chmod +x install.sh &amp;&amp; ./install.sh</code></pre>
  </li>
  <li>
    <strong>Windows:</strong><br>
    Clone or download the repository and double-click <code>install.bat</code>.
  </li>
</ul>

<hr>

<h2>Slash Commands</h2>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/play &lt;song&gt;</code></td>
      <td>Play a song or playlist (YouTube / Spotify URL or live autocomplete search)</td>
    </tr>
    <tr>
      <td><code>/queue</code></td>
      <td>View the paginated music queue and active playback modes</td>
    </tr>
    <tr>
      <td><code>/skip</code></td>
      <td>Skip the current track (uses smart Vote-Skip when 3+ listeners are in VC)</td>
    </tr>
    <tr>
      <td><code>/remove &lt;position&gt;</code></td>
      <td>Remove a specific track from the queue</td>
    </tr>
    <tr>
      <td><code>/clear</code></td>
      <td>Clear all upcoming tracks in the queue</td>
    </tr>
    <tr>
      <td><code>/seek &lt;time&gt;</code></td>
      <td>Jump to a specific timestamp (e.g., <code>1:30</code>)</td>
    </tr>
    <tr>
      <td><code>/filter &lt;preset&gt;</code></td>
      <td>Apply real-time FFmpeg filters (<code>Bassboost</code>, <code>Nightcore</code>, <code>Slowed + Reverb</code>, <code>8D</code>, <code>Karaoke</code>, <code>Off</code>)</td>
    </tr>
    <tr>
      <td><code>/autoplay</code></td>
      <td>Toggle automatic related-track playback when the queue empties</td>
    </tr>
    <tr>
      <td><code>/247</code></td>
      <td>Toggle 24/7 mode (stays connected when idle and auto-rejoins after bot restarts)</td>
    </tr>
    <tr>
      <td><code>/favorite</code> / <code>/mixtape</code></td>
      <td>Save liked tracks and queue your personal shuffled mixtape</td>
    </tr>
    <tr>
      <td><code>/top</code></td>
      <td>View or play the server's Top 10 most-played songs</td>
    </tr>
    <tr>
      <td><code>/stop</code></td>
      <td>Stop playback, clear the queue, reset voice channel status, and disconnect</td>
    </tr>
    <tr>
      <td><code>/debug</code></td>
      <td>Inspect RAM usage, uptime, <code>yt-dlp</code>/FFmpeg status, and active voice state</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Custom Monochrome Icons</h2>
<p>To avoid default colored emojis, upload monochrome white icons (such as Lucide or Phosphor PNGs) under <strong>Discord Developer Portal → Your App → Emojis</strong>, then paste their <code>&lt;:name:id&gt;</code> strings into the <code>emojis</code> section of <code>config.json</code>.</p>

<hr>

<h2>Troubleshooting Datacenter / VPS IP Blocks</h2>
<p>If hosting on a cloud VPS where YouTube returns <code>HTTP 429</code> or <code>Sign in to confirm you're not a bot</code>:</p>
<ol>
  <li>Keep <code>"preferSoundCloud": true</code> enabled in <code>config.json</code> for fast, unblocked search playback.</li>
  <li>Ensure <code>./bin/yt-dlp</code> is on the nightly channel (<code>./bin/yt-dlp --update-to nightly</code>) with <code>bgutil-ytdlp-pot-provider.zip</code> placed in <code>~/.yt-dlp/plugins/</code>.</li>
  <li>Optionally export cookies from a burner YouTube session into <code>cookies.txt</code> and set <code>"cookiesPath": "./cookies.txt"</code> in <code>config.json</code>.</li>
</ol>

<hr>

<h2>License &amp; Attribution</h2>
<p>Copyright © 2026 <strong>dassayanhya</strong>. Licensed under the <strong>Apache License 2.0</strong>.<br>
You may use, modify, and distribute this software provided that clear credit and a link back to <a href="https://github.com/dassayanhya/Lightweight-Discord-MusicBot">Lightweight-Discord-MusicBot</a> are preserved.</p>