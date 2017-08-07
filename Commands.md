#### List of Cogs:
[**Parrot**](#parrot) - commands allowing you to interact with the bot as a pet  
[**Heist**](#heist) - a game where you and a crew go out to steal credits from lucrative vaults

---

### Parrot
###### Commands allowing you to interact with the bot as a pet
#### Starvation
Every day at a certain time, Parrot generates a random appetite number. Parrot's appetite is the maximum number of food pellets he can be fed for the day. At the same time that Parrot generates a new appetite, Parrot also checks how much he has been fed by users. If he was not fed at least 50% of his previous appetite, he advances to the next phase of starvation. The time at which Parrot does the above can be set by "!parrot setstarvetime". 

#### Perching
Every 20 minutes, Parrot perches on a random user (can be nobody) who has fed him the same day. The chance of a user being perched on is the percentage of Parrot's appetite that user fed him. Parrot can perch on the same person multiple times in a row. When Parrot is perched on someone, that person has access to `!parrot steal`, `!parrot airhorn`, and [Heist boost](#heist-boost). 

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
  - **`setstarvetime <hour> <minute>`** *bot owner only*  
Set the time of day that Parrot checks if he has starved and generates a new appetite. **This command takes UTC (Coordinated Universal Time).** Parrot runs off of UTC and will not adjust for daylight saving time.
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

#### Heist boost
The person Parrot is perched on has the option of boosting their Heist run when they use `!heist play`. Boosting Heist will double the number of credits in the vault and will temporarily set the chance of success to 100%. Each perched user can only use heist boost once a day.