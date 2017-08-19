#### List of Cogs:
[**Parrot**](#parrot) - commands allowing you to interact with the bot as a pet  
[**Heist**](#heist) - a game where you and a crew go out to steal credits from lucrative vaults  
[**Quiz**](#quiz) - a Kahoot-like trivia game  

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