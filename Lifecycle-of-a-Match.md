# Intro
A match in MatchExec is broken down into 5 stages: Create > Gather > Assign > Battle > Complete. The Circle at the top right of each match card shows its current stage. Each 20% of the circle filled is a stage of the match.

We will go through each stage as we create and play a match.

---

# Create
Start by clicking Create Match at the top right of the Matches page. Then select the game for this match. 

Fill out all the relevant info. Title, Date Time, and Rules Type are required, the rest are optional.

If you want announcements to go out, add them here. Click the Plus sign and then select Minutes/Hours/Days and enter your value.

The next screen is where you add maps. This works a little differently for some games but it's self-explanatory. Click the Plus button then select the Map/Game Mode. Repeat to add additional maps. 

You can click Create Match. You will notice Start Signups is checked by default. This moves the match into the Gather Phase.

Nothing else happens in the Create stage.

---

# Gather

When a match enters the Gather stage the following happens:
 - An embed gets posted to any channel set with a thread with details for each map. It has a sign-up button for people to sign up for the match. 
 - A Discord event is created and links to the Match embed full of info

Players can now sign up for the match. When they do a message gets sent to any channel setup for signup events. 

The match card on the matches page will now look like this:

![Matches Card](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/WebScreenshots/MatchCard.png?raw=true)

The Circle is 40% filled because we are in the Gather Stage, and info for the match is displayed. **You can click the card to view extra into about it.**

You can start assigning players to teams at this point, we will go over that next.

---

# Assign

Once a Match enters the Assign stage, the Match signup is closed, and the match embed is edited to say that sign-ups are closed. You can assign players in both the Gather and Assign stages. 

Clicking the Assign Players button on a match's card opens this modal:

![Assign Players Modal](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/Wiki/MatchLifecycle/AssignPlayers.webp?raw=true)

Each player that is signed up has a card. You can use the dropdown on each card to assign them to a team. On desktop you can also drag and drop. When players sign up, they default to the Reserve team.

Each player's card has a map icon, enable it by clicking it. Each player that has this is a "Match Commander". Currently this only does something if the match has map codes set, it will PM these people the codes before each round. It will be used for more in the future.

Under each team name is a Voice Channel drop down. You can assign any Voice channel you have setup on the Channels Page to each team. This will be used in notifications and embeds so each player knows here to go.

Press Save Team Assignments to save choices.

Click Start Battle on the match card to move the match into the Battle Stage, for when the match starts.

---

# Battle

When a match enters the Battle stage, a message goes out if enabled saying the match is starting and who is on what team, and what voice channel they should join.

Anyone with the Match Commander role will get a PM with the first Map's code if Map Codes are set. 

The match card will now have a button named Score. Pressing it will open the Scoring window

![Scoring modal](https://github.com/slamanna212/MatchExec/blob/main/.github/assets/Wiki/MatchLifecycle/Scoring.webp?raw=true)

When the map is over, pick the team that won it. A message will go out in discord, if enabled, declaring the winner. Match Commanders will get the next map's map code. Do the same process for any remaining maps. 

When the match is over, another Discord message goes out declaring a winner. The match then automatically moves to the Complete stage.

---

# Complete

When a match enters this stage, it moves from the Matches page to the History page. You can view its details and who won each map by clicking on the card. 