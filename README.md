# Morning Brief ☀️

A fast, privacy-first, local productivity and research dashboard built with **Python (Flask)** and **Vanilla JavaScript** (no build step, no heavy frontend frameworks). It runs strictly on `127.0.0.1` (localhost) and brings your daily essentials—Gmail, Google Calendar, Tasks, News, arXiv Research Papers, Spotify, Weather, and a Pomodoro Focus Timer with a GitHub-style activity heatmap—into one clean interface.

---

## ✨ Features

* **Dynamic Header & Greetings:** Auto-fitting, multilingual rotating greetings with built-in support for special occasions and festivals (e.g., Halloween, Diwali, Holi, New Year), a live digital clock, local weather, and a one-sentence daily summary.
* **Smart Mail (Gmail):** Ranks incoming messages by importance, lets you **Pin** or mark emails as **Done** (syncing read status with Gmail), and explains *why* an email was surfaced.
* **Curated Research Papers (arXiv):** Fetches the latest and trending papers for your custom topics from the arXiv API, complete with expandable abstracts, direct PDF links, caching, and built-in rate-limit/retry protection.
* **News & Read Later:** Categorized news feeds with one-click bookmarking to a local **Read Later** list shared across both news and papers.
* **Focus Timer & Activity Heatmap:** Customizable Pomodoro timer (Focus, Short Break, Long Break) with audio chimes, desktop notifications, and a scrollable, GitHub-style focus heatmap with dynamic month labels.
* **Google Calendar & Tasks:** View today's schedule with live-event highlighting and meeting links, manage local tasks with due dates, and **Push to Calendar** directly from your task list.
* **Spotify Now Playing:** Displays your currently playing track and album art with Previous, Play/Pause, and Next controls.
* **Dark & Light Mode:** Toggleable theme persisted in `localStorage`.
* **Demo Mode:** Preview the entire UI with sample data before connecting any APIs.

---

## 🛠️ Tech Stack

* **Backend:** Python 3, Flask, SQLite (`store.py`), JSON caching
* **Frontend:** Plain HTML5, CSS3, Vanilla JavaScript (`app.js`)
* **Integrations:** Gmail API, Google Calendar API, arXiv API, Spotify API, Weather API

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/morning-brief.git
cd morning-brief
```

### 2. Install Dependencies
It is recommended to use a virtual environment:
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
```
*(Core dependencies include `flask` and the Google/Spotify client libraries used by your enabled integrations.)*

### 3. Preview in Demo Mode
Want to see the dashboard immediately without setting up any API keys? Run:
```bash
python app.py --demo
```
Your browser will automatically open to `http://127.0.0.1:5057` populated with sample data.

---

## ⚙️ Configuration (`config.json`)

Create or edit `config.json` in the root directory next to `app.py`. You can enable or disable individual panels (`gmail`, `calendar`, `papers`, `weather`, `spotify`) at any time.

Key sections in `config.json`:
* **`user_name` & `greetings`:** Personalize your header and add greetings in multiple languages.
* **`port`:** Default is `5057`.
* **`cache_minutes`:** Controls how long each panel (`mail`, `calendar`, `news`, `papers`, `weather`) caches responses before fetching fresh data.
* **`papers`:** Define your arXiv `queries` (with `label` and `query`), `per_query` limit, and `max` total papers.
* **`timer`:** Default lengths for `focus_minutes`, `break_minutes`, `long_break_minutes`, and `sessions_before_long_break`.

### Connect Google (Gmail & Calendar)
1. Create a project in the [Google Cloud Console](https://console.cloud.google.com/).
2. Enable the **Gmail API** and **Google Calendar API**.
3. Create **OAuth 2.0 Desktop App** credentials and download the `credentials.json` file into your project directory.
4. Run `python app.py` and complete the one-time browser authentication flow.

### Connect Spotify
1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/).
2. Add your Client ID, Client Secret, and Redirect URI to the `spotify` section of `config.json` and set `"enabled": true`.

---

## 🖥️ Running the Dashboard

Start the local server:
```bash
python app.py
```
* Use `python app.py --no-browser` if you don't want it to automatically open a browser tab.
* The server only accepts connections from `127.0.0.1` / `localhost` for security.

### Auto-Start on Windows Boot
To launch the dashboard automatically in the background whenever you turn on your PC:
1. Create a file named `start_dashboard.bat` with the following content (update the path to your project folder):
   ```bat
   @echo off
   cd /d "C:\path\to\morning-brief"
   start "" pythonw app.py
   ```
   *(If using a virtual environment, replace `pythonw` with `venv\Scripts\pythonw.exe`.)*
2. Press **`Win + R`**, type `shell:startup`, and press **Enter**.
3. Move `start_dashboard.bat` into the Startup folder.

---

## 📁 Project Structure

```text
morning-brief/
├── app.py              # Local Flask server, API routes, and caching
├── papers.py           # arXiv API fetcher with rate-limit & retry handling
├── news.py             # News feed aggregator
├── weather.py          # Weather fetcher
├── google_data.py      # Gmail & Google Calendar integration
├── spotify_data.py     # Spotify playback & now-playing integration
├── ranking.py          # Email importance scoring logic
├── store.py            # SQLite database for tasks, bookmarks, and mail state
├── demo.py             # Sample data generator for --demo mode
├── config.json         # User configuration (keep private / gitignore secrets)
├── data/
│   └── focus.json      # Focus timer history for the heatmap
└── static/
    ├── index.html      # Dashboard layout
    ├── style.css       # Styling & themes
    └── app.js          # Frontend logic & DOM rendering
```

---

## 🔒 Privacy & Security Notes

* **Local-Only:** `app.py` enforces a strict `localhost` / `127.0.0.1` host check on every request to prevent DNS-rebinding attacks.
* **Before Pushing to GitHub:** Make sure to add `config.json`, `credentials.json`, `token.json`, `data/`, and any `.db`/`.sqlite` files to your `.gitignore` so you don't accidentally publish your personal API keys, OAuth tokens, or focus history.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
