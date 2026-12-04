import csv
from collections import Counter

with open("matches.csv", "r", encoding="utf-8-sig") as file:
    matches = list(csv.DictReader(file))

print("=" * 45)
print("       IPL MATCHES DATA ANALYSIS")
print("=" * 45)

print("\n1. TOTAL MATCHES")
print("Total Matches:", len(matches))

seasons = Counter()

for match in matches:
    season = match.get("season") or match.get("Season") or ""

    if season.strip():
        seasons[season.strip()] += 1

winners = Counter()

for match in matches:
    winner = match.get("winner", "")

    if winner:
        winners[winner] += 1

print("\n2. TOP 5 WINNING TEAMS")

for team, wins in winners.most_common(5):
    print(team, ":", wins, "wins")

venues = Counter()

for match in matches:
    venue = match.get("venue", "")

    if venue:
        venues[venue] += 1

print("\n3. TOP 5 STADIUMS")

for venue, count in venues.most_common(5):
    print(venue, ":", count, "matches")

toss = Counter()

for match in matches:
    decision = match.get("toss_decision", "")

    if decision:
        toss[decision] += 1

print("\n4. TOSS DECISIONS")

for decision, count in toss.items():
    print(decision, ":", count)

toss_wins = 0

for match in matches:
    if match.get("toss_winner") == match.get("winner") and match.get("winner"):
        toss_wins += 1

print("\n5. TOSS WINNER ALSO WON THE MATCH")
print("Total:", toss_wins)

players = Counter()

for match in matches:
    player = match.get("player_of_match", "")

    if player:
        players[player] += 1

print("\n6. TOP 5 PLAYERS")

for player, awards in players.most_common(5):
    print(player, ":", awards, "awards")

print("\n7. ALL TEAM WINS")

for team, wins in winners.most_common():
    print(team, ":", wins)

results = Counter()

for match in matches:
    result = match.get("result", "")

    if result:
        results[result] += 1

print("\n8. MATCH RESULT ANALYSIS")

for result, count in results.items():
    print(result, ":", count)

print("\n9. MOST SUCCESSFUL TEAM")

if winners:
    team, wins = winners.most_common(1)[0]
    print("Team:", team)
    print("Total Wins:", wins)

print("\n" + "=" * 45)
print("       IPL ANALYSIS COMPLETED!")
print("=" * 45)
