#### List of Cogs:
[**Parrot**](#parrot) - commands allowing you to interact with the bot as a pet  
[**Heist**](#heist) - a game where you and a crew go out to steal credits from lucrative vaults  
[**Quiz**](#quiz) - a Kahoot-like trivia game  
[**Steal**](#steal) - steal credits from other users and spend credits on upgrades

---

### Parrot
###### Commands allowing you to interact with the bot as a pet
#### Starvation
Every day at a certain time (which I will refer to as "starve time"), Parrot generates a random appetite number. Parrot's appetite is the maximum number of food pellets he can be fed for the day. At the same time that Parrot generates a new appetite, Parrot also checks how much he has been fed by users. If he was not fed at least 50% of his previous appetite, he advances to the next phase of starvation. 

#### Perching
Every so many minutes (which I will refer to as the "perch interval"), Parrot perches on a random user (can be nobody) who has fed him the same day. The chance of a user being perched on is the percentage of Parrot's appetite that user fed him. Every day, the first perch after Parrot's starvetime is decided by the previous day's feeding data. Parrot can perch on the same person multiple times in a row.  While Parrot is perched on someone, that person has access to `!parrot steal`, `!parrot airhorn`, and [Heist boost](#heist-boost).

#### Collecting
Parrot collects credits for users who have fed him throughout the day, based on how many pellets they have fed him and how much time is left of the day. The earlier a user feeds Parrot, the more times he will collect credits for them during the day. At the end of the day, he deposits the credits into each user's bank account. Currently, if you feed Parrot 6 hours before starvetime, Parrot will give you as many credits as it cost you to feed him the pellets you fed him that day. If you feed Parrot right at the beginning of the day (in other words, right after starvetime), Parrot will give you 1.5 * the cost of feeding him the pellets you fed him that day. However, feeding more than 50 pellets will not cause Parrot
to give you any more coins than he would if you fed him 50.

#### Commands
- **`!feed <# of pellets>`**  
Spend credits to feed Parrot some pellets
- **`!parrot <subcommand>`**
  - **`info`**  
View Parrot's appetite, fullness level, age, stage of starvation, and time until the next starvation check. The date and time at the bottom of the response is the last time Parrot was updated.
  - **`feeders`**  
View a list of users who have fed Parrot, how many pellets they fed, and their chance of being perched on.
  - **`steal <target>`** *perched user only*  
Have Parrot steal a random number of credits (capped at 1000) from a target user. A lower number is more likely than a higher number. Parrot will not steal from someone who has fed him the same day, nor will he steal from the same person twice on the same day. Each perched user can only use this once every unique perch. That means that if you are perched on, you can only use steal once until you are perched on again (possibly at the next 20 minute interval).
  - **`airhorn <channel>`** *perched user only*  
Make Parrot play an air horn sound into a voice channel. The user does not have to be in the voice channel. Parrot must not be currently playing a song. Each perched user can only use this 3 times a day.
  - **`setcost <cost in credits>`** *server admins only*  
Set the cost of feeding Parrot one pellet.
  - **`starvetime <hour> <minute>`** *bot owner only*  
View the current starve time if hour and minute are not specified, or change Parrot's starve time. **This command takes UTC (Coordinated Universal Time).** Parrot runs off of UTC and will not adjust for daylight saving time.
  - **`perchinterval <minutes>`** *bot owner only*  
View the current perch interval if minutes is not specified, or change the perch interval. The perch interval must be a factor or multiple of 60, and must be between 1 and 1440 inclusive.
  - **`checknow`** *bot owner only*  
Have Parrot perform a starve check and appetite reset immediately. This can cause Parrot to move on to the next stage of starvation or even die.

---

### Heist
###### A game where you and a crew go out to steal credits from lucrative vaults
#### Credit and documentation
This cog was not made by me (Keane). The cog was taken from [https://github.com/Redjumpman/Jumper-Cogs](https://github.com/Redjumpman/Jumper-Cogs). View the documentation there.

#### Modifications
- The success rate specified during target creation is the actual chance of success for every crew member during the heist.
- The way outcomes are assigned was modified so that the same outcome could happen to multiple crew members.
- Heist was integrated with Parrot for Heist boost.
- The target selection logic was changed to choose the best target.
- The way outcomes are assigned was modified so that the perched user always gets a positive outcome.

#### Heist boost
The person Parrot is perched on is guaranteed to have a positive outcome whenever they play Heist. They also have the option of boosting their Heist run when they use `!heist play`. Boosting Heist will double the number of credits in the vault and will temporarily set the chance of success to 100% for the entire crew. Each perched user can only use heist boost once a day.

---

### Quiz
##### A Kahoot-like trivia game
#### Game format
You have ten seconds to answer each question by typing the letter of the answer choice. The faster you submit a correct answer, the more points you earn. Submitting a wrong answer will not change your score, but only your first answer is submitted. There are 20 questions in a game.

#### Formulas
The formula for how many points you get for a correct answer is:  
```
round(1000 * (1 - (time_taken / 20))) where time_taken is the number of seconds it took you to answer the question.
```

The formula for how many credits you win at the end of the game is:  
```
adj = score / 100 where adj is an adjusted score

adj < 157: .0002 * adj^2.9,
adj >= 157: .6625 * e^(.0411 * adj) + 50
```

#### Credit for questions
The questions that Quiz uses are from [Open Trivia Database](https://opentdb.com/). 

#### Commands
- **`!quiz <subcommand>`**
  - **`play`**  
Start or join a quiz game.

---

### Steal
##### Steal credits from other users and spend credits on upgrades
#### Upgrades
There are currently 3 upgrades available. Each have unique benefits which can be improved by spending credits to increase their level. Certain benefits are unlocked at certain levels. The maximum level for any upgrade is 99. You can only have one upgrade active at a time. An active upgrade gives you the benefits described below. You can level up other upgrades than the one you have active, but their benefits will not work until you switch your active upgrade. 
- **Elite Raid**
  - (passive) *Big Bags*:  
Elite Raid's level is your chance of stealing double the number of credits you would normally steal. This does not double the Bigger Bags bonus.  
  - (lvl 33) *Bigger Bags*:  
Steal 10% of your target's wealth on top of what you would normally steal.  
  - (lvl 66) *Vandalism*:  
Whenever you steal, 1/3 chance to damage your target's security equipment if they have Advanced Security active. This reduces your target's Advanced Security level by 5.  
  - (lvl 99) *Capture Hostage*:  
Whenever you steal, if the steal is successful, you have a 1/10 chance to capture a hostage. This means you steal 110% of their credits. Because their credit balance cannot go below 0, the last 10% is received as a bonus from the bot and is not actually taken from your target.  
- **Advanced Security**
  - (passive) *Trap*:  
Advanced Security's level is your chance of capturing invaders for a reward of 1000 credits whenever an attempt to steal from you fails.  
  - (lvl 33) *Observant Guards*:  
Whenever someone fails to steal from you, you are immediately notified of who attempted the steal and what their active upgrade was.  
  - (lvl 66) *Witnesses*:  
If someone attempts to steal from you and their active upgrade is Blackmarket Finances, your guards are witnesses in a court of law and the person is found guilty. The court punishes them by reducing their Blackmarket Finances level by 5. This has a chance of happening regardless of whether the steal succeeded or failed.  
  - (lvl 99) *Remote Location*:  
Move your assets to a hidden island far, far away. All success chances of stealing from you are reduced in half. Currently, all upgrades have a 33% chance of stealing from an Advanced Security user. Remote Location will reduce that chance to 16.5%.  
- **Blackmarket Finances**
  - (passive) *Shady Income*:  
Blackmarket Finances' level is the number of credits you receive every hour from your underground businesses.  
  - (lvl 66) *Big Boss*:  
Whenever an Elite Raid user attacks you, there is a 1/3 chance that you fund the Elite Raid team behind the scenes. Whether the steal succeeds or fails, you have the fools kicked out of your crime organization for being so insolent. This reduces the attacker's Elite Raid level by 5.  
  - (lvl 99) *Good Deal*:  
The cost of leveling up all other upgrades is reduced in half. Blackmarket Finances does not have to be your active upgrade for this to be in effect.  

#### Matchups Summary
Remember, this applies to the active upgrade for each user.  
```
Attacker v Defender: chance of successful steal, possibility of reducing level reduction  
ER v ER: 66%  
ER v AS: 33%, AS could lose levels  
ER v BF: 66%, ER could lose levels  

AS v ER, 33%  
AS v AS, 33%  
AS v BF, 33%  

F v ER, 50%  
F v AS, 33%, BF could lose levels  
F v BF, 50%  
```

#### Cost of upgrading
The function for the total credits that must be spent to reach upgrade level x is `5x^1.933`. This means that the cost to upgrade is `5(currentlvl + 1)^1.933 - 5(currentlvl)^1.933`.

#### Do people know when you steal from them?
- When you steal from someone, the victim receives no notification of what happened unless they have an upgrade active that enables that for them (for example, Advanced Security at least level 33).
- Every day at a certain time, a Royal Navy report is released revealing how many steal attempts were successful in the past 24 hours and how many different members did those steals.

#### Commands
- **`!steal`**  
Enter the cog's main menu, which is in a direct message the bot sends to you. This allows you to keep your upgrades and stealing activity a secret from other members of the server.

#### Options
- **Steal**  
Steal a randomly generated number of credits from someone, up to a maximum of 2000. Lower numbers are more likely than higher numbers. The odds of success are detailed above. This has a 60 minute cooldown.
- **Upgrade**  
Spend credits to level up your upgrades.
- **Activate**  
Change which upgrade is currently active for you. This has a 60 minute cooldown.