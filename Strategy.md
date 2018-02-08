# Strategy
## General Tips
The following tips are meant for generic situations. You might be in for a rude awakening if you just blindly apply these.
### Start
Build `harvester`s to quickly gather some resources. In early levels (or against tricky opponents), you can also build some `attacker`s to defend against rushes. This doesn't make much sense in later campaign levels however, as your opponent starts with a much bigger fleet and will crush you anyway if you are discovered early.

### Mid-game
Then, expand your operations, using fortifications like the `tri-base` and optionally some smaller units to scout and keep your opponent from fortifying most data wells (at least keep those near you clear). Avoid the opponent's fleet and retreat if you have to.

Now you can start using the (hopefully) steady stream of resources to build strong units that can take on the opponent's fleet(s). Build them in locations that aren't likely to be attacked yet are close to where you want them to fight.

### "Late"-game
Start attacking fortifications and fleets once some of the stronger processes are built. Try to keep the initiative and don't get swarmed or outmaneuvered! In the campaign, especially on Normal, you can easily build processes for < 700 data that can destroy an entire fleet (see e.g. `templates/pkill.c` in the `experiments` branch).

## Campaign
### Sequence
There are many ways of fighting through the campaign, I did it as follows:

**blue** 1-2 (upgrade your `commander`s after this)

**blue** 3 (use interface objects on `commander` and `tri-base`)

**green** 1 (see `templates/repair.c`)

**green** 2 (upgrade `tri-base`)

**orange** 1 (upgrade `commander`)

**yellow** 1 -> **orange** 2 (upgrade `commander`, see `pkill` for ideas)

**purple** 1-2 (you can use `pkill` now)

and then the rest in any order.

### Specific Tips
In **green** levels, there is an abundance of data. Try to conquer and fortify the middle before moving in to destroy the opponent's bases. Your first attack might not succeed but your economic advantage will decide the game eventually.

In **orange** levels, data is scarce. use static processes sparingly, assisted by mobile processes, to create and maintain a "siege" on the opponent's base (so you get almost all of the resources). Move in when you have a strong fleet and are confident you can crush the defenses.

The other levels are fairly generic, **red** levels are very nasty and outright unfair (but doable).

## Design Tips
TBD