#### List of Commands:
[**Parrot**](#parrot) `commands allowing you to interact with the bot as a pet`

---

#### Parrot
###### Commands allowing you to interact with the bot as a pet
Every so often, Parrot generates a random appetite number. Parrot's appetite is the maximum number of food pellets he can be fed for the day. At the end of each time interval, Parrot checks how much he has been fed by users. If he has not been fed at least 50% of his appetite, he advances to the next phase of starvation. The length of time between checks can be set by "!parrot setstarvetime". 
- !feed \<# of pellets> `spend credits to feed Parrot some pellets`
- !parrot \<subcommand>
  - info `view Parrot's appetite, fullness level, age, stage of starvation, and time until the next starvation check`
  - setcost \<cost in credits> `set the cost of feeding Parrot one pellet (server admins only)`
  - setstarvetime \<time in seconds> `set the length of time between starvation checks (server admins only)`