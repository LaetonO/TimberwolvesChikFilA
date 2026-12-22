import time
import requests

ALERT_URL = "https://ntfy.sh/my_timberwolves_chicken_alerts"
TIMBERWOLVES_ABBR = "MIN"

HEADERS = {
    "User-Agent": (
        "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
        " (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
    ),
    "Accept": "application/json",
}


def send_alert(message):
    print(f"\n[ALERT]: {message}")
    try:
        requests.post(ALERT_URL, data=message.encode("utf-8"), timeout=10)
    except Exception as e:
        print(f"Failed to deliver notification: {e}")


def get_active_home_game():
    url = "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard"
    try:
        res = requests.get(url, headers=HEADERS, timeout=10)
        res.raise_for_status()
        data = res.json()
    except Exception as e:
        print(f"Error fetching scoreboard: {e}")
        return None, None

    for event in data.get("events", []):
        competitions = event.get("competitions", [{}])[0]
        competitors = competitions.get("competitors", [])

        home_team = next(
            (c for c in competitors if c.get("homeAway") == "home"), None
        )
        if (
            not home_team
            or home_team.get("team", {}).get("abbreviation") != TIMBERWOLVES_ABBR
        ):
            continue

        wolves_team_id = str(home_team.get("team", {}).get("id"))
        status = event.get("status", {})
        state = status.get("type", {}).get("state")
        period = status.get("period", 0)
# only runs if the game is in the fourth quarter
        if state == "in" and period >= 4:
            return event.get("id"), wolves_team_id

    return None, None


def monitor_4th_quarter(game_id, wolves_team_id):
    summary_url = (
        "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary"
        f"?event={game_id}"
    )
    alert_sent = False

    while not alert_sent:
        try:
            res = requests.get(summary_url, headers=HEADERS, timeout=10)
            res.raise_for_status()
            data = res.json()
        except Exception as e:
            print(f"Error fetching game summary: {e}")
            time.sleep(15)
            continue

        plays = data.get("plays", [])
        q4_misses = []

        for play in plays:
            period = play.get("period", {}).get("number", 0)
            text = play.get("text", "")
            team_id = str(play.get("team", {}).get("id"))

            # only count opponent misses in the 4th quarter or OT
            if period >= 4 and "misses free throw" in text and team_id != wolves_team_id:
                q4_misses.append(play)
# checks for consecutive misses looping through all plays that are missed free throws from the other team
        for i in range(len(q4_misses) - 1):
            p1, p2 = q4_misses[i], q4_misses[i + 1]
            t1, t2 = p1.get("text", ""), p2.get("text", "")

            if "1 of 2" in t1 and "2 of 2" in t2:
                a1 = p1.get("participants", [{}])[0].get("athlete", {}).get("id")
                a2 = p2.get("participants", [{}])[0].get("athlete", {}).get("id")

                if a1 and a1 == a2:
                    player_name = (
                        p1.get("participants", [{}])[0]
                        .get("athlete", {})
                        .get("displayName", "Opponent")
                    )
                    send_alert(
                        f"BRICKEN FOR CHICKEN! {player_name} missed 2 consecutive"
                        " free throws in the 4th quarter! Claim your"
                        " Chick-fil-A sandwich before 10:30 AM tomorrow!"
                    )
                    return

        status_state = (
            data.get("header", {})
            .get("competitions", [{}])[0]
            .get("status", {})
            .get("type", {})
            .get("state")
        )
        if status_state == "post":
            print("Game ended without triggering the promotion.")
            break

        time.sleep(30)


if __name__ == "__main__":
    game_id, wolves_team_id = get_active_home_game()
    if game_id:
        print(f"Monitoring game ID: {game_id}")
        monitor_4th_quarter(game_id, wolves_team_id)
    else:
        print("No active Timberwolves home game right now.")
