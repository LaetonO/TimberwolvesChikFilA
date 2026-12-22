# Timberwolves Free Chik-Fil-A Alert

This is an automated Python project that monitors live Minnesota Timberwolves home games and sends a notification using [ntfy.sh](https://ntfy.sh/) whenever an opposing player misses two consecutive free throws in the 4th quarter (or overtime).

## Here's How It Works!

1. **Check During Typical Game Times:** GitHub Actions runs on a cron schedule during typical NBA game windows (evenings and weekend afternoons).
2. **Detects Games:** `wolves_chicken.py` queries ESPN's public NBA scoreboard API to check if the Wolves are playing at home and are currently in the 4th quarter (or OT) since this is the only time for free Chik-Fil-A.
3. **Monitors the Play By Play:** If active, the script polls the game summary every 30 seconds, filtering strictly for **opponent** free throw misses (`1 of 2` followed by `2 of 2` by the same player).
4. **Alert:** As soon as the promotion triggers, it sends a notification to your `ntfy.sh` topic and exits. If the game isn't in the 4th quarter, the alert exits pretty quickly thereafter.

## Structure

There's really only two main files for this project:

* `wolves_chicken.py` — Main monitoring script using ESPN's scoreboard and summary APIs.
* `.github/workflows/wolves.yml` — GitHub Actions workflow that runs the script automatically.

## Setup

### 1. Subscribe to Alerts
Download the **ntfy** app or open it in your browser, and subscribe to the topic URL set in `ALERT_URL` inside `wolves_chicken.py` (for example, `https://ntfy.sh/my_timberwolves_chicken_alerts`).

> **Tip:** Since public `ntfy.sh` topics can be subscribed to by anyone who guesses the name, consider changing the topic string in `ALERT_URL` to something unique.

### 2. Automated Alerts
The workflow in `.github/workflows/wolves.yml` handles scheduling automatically:
* Runs every 5–15 minutes during typical game windows.
* Uses `concurrency` with `cancel-in-progress: false` so runs don't stack up while a game is actively being monitored.

To try it out manually:
1. Go to the **Actions** tab in this repo.
2. Select **Wolves Chicken Monitor** from the left sidebar.
3. Click **Run workflow** → **Run workflow**.
