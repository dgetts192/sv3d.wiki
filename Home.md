# sv3d wiki
## Premise
FPS RPG crew based space exploration/combat
procedurally generated, “run-based” space roguelike (not specifically - “roguelike” implies that there is a single set goal or end-game boss that must be defeated as in the original Rogue game, which may not necessarily be the case)
mixture of procedural and hand-designed locations (both in space and terrestrial: derelict infested space stations aka space dungeons, friendly stations and planets)
mixture of procedural and hand-designed NPCs (random space pirates, alien threats, interactable NPCs who can be hostile or friendly and have lore in the game universe, a la Dark Souls)
meaningful NPC interaction (taking on board a refugee might mean rewards further down the line, or he might try and shank your pilot when he’s trying to go through the space mcdonalds drive thru). NPC ships might lead you into ambushes, or might lead you to some sick ass loot. 
character customisation and development (procedurally generated gear, complex skill systems which aren’t a fucking 3 tier skill tree with 2 options on each tier which offer some shitty boring bonus like 0.0001% extra reload speed for each point like they always do)
complex ship mechanics including piloting, ship-to-ship combat mechanics, electronic warfare, ship system management (eg, engines, airlock, life support etc)
individual player skill mechanics (so that each role or task has a relatively steep learning curve and relies on a good balance of character stats and player skill)
lots of space vibes™ , vibes out the ass™  (its a fucking space road trip with your mates, of course it should have vibes)
satisfying first person play: combat (shooting mechanics, possible melee mechanics given the close-quarters nature of being on board a ship), exploration (environment-dependant play, for example requiring a cumbersome space suit if life support is disabled, or if you need to do external repairs or a manual boarding)
tons of fucking loot, i love loot
deep lore that isn’t in your face. Dark Souls does this really well. Could have item descriptions for personal items (unique guns or gear) as well as ship parts (see: legendary-tier engines with some lore fragments attached) 


## Unique Points
Games like FTL, Binding of Isaac, Risk of Rain, Spelunky etc have shown the replayability of procedurally generated roguelike games, but are all mainly single-player oriented (with the exception of Risk of Rain I guess, some of the others have shitty tacked-on multiplayer systems). 

The unique thing about this idea is that survival does not depend on any single player but how well the crew handles itself in unforeseeable random circumstances. Hence, this is not an RPG in the sense that you spend 400000 hours grinding out the best loot and highest XP levels in order to pass what is basically a binary check against a bosses stats with almost negligible player skill requirements (i am looking at you diablo 3) , it’s a game where sometimes you will be dealt an unfortunate hand (like tough rooms and bad item drops in Binding of Isaac, random encounters of ships that “counter” your ship design in FTL) but you have to pull together and play well as a team to try and overcome it. Ideally, I envision a run lasting a lot longer than the games mentioned if the players are competent.

The game should feel hectic at times - there is too much to do on board the ship for people to just be stood around. Each player could maybe have to fulfill multiple roles and dash around the ship performing tasks in order to be fully efficient. 

This also works to create a modular game which we can always add to (like the Isaac: Rebirth DLCs which just add new content to the base game). New items, ship pieces, skills etc can be easily added to the game later.


## High Priority Elements
### Character Design & Progression
skills/talents/perks customisation 
possibly a blind skill tree: new skills are revealed as the player does actions in the game world
a combination of a “do-it-to-improve-at-it” and a “spending” system: a tentative example would be that you earn “gunner” XP for using the stationary guns on the ship, which you can then only spend on various gunner-related perks (eg last shot in mag does bonus damage) or skill enhancements (eg faster reload, faster turret rotation).
unenforced role-based play (your pilot doesn’t have to fly the ship - if he gets incapacitated you don’t lose, someone else can do it but they’re probably way shitter)
permadeath system
if a crew member dies, you have to leg it back to a friendly station to “hire” (generate) a new crew member for them. Maybe he can spectate or be generating a new player while the crew makes their way back. This will make a player get attached to certain characters - possibly give them some randomised starting attributes each time
if the whole crew dies, generate a whole new crew and ship and start again
this system may sound contrived and annoying, but i think it would add longevity and replayability (much like permadeath in other games does: see FTL, binding of isaac)

### Ship Design & Progression
modular rooms (ie, various rooms linked by corridors)
modular systems (ie, installable and upgradable life support, engines etc)
has to respond like a dynamic and “real” system (ie, if the enemy “hacker” fucks about with your power allocation, he can disable your lights or power down certain doors so they don’t open)
module/system damage (getting shot in the engines can damage/disable your engines, getting shot too many times in your canopy can cause it to crack and cause an air leak)
the installed systems will not be enforced (like they are in Pulsar). Different systems can be installed or swapped out depending on how the crew wants to play (like in FTL where you can install a boarding teleporter or a cloaking device or a medical bay, each offering different gameplay mechanics)

### Crew Progression
crew based activities and rankings
possibly some kind of “metagame” involving the ranking of your crew vs. NPC crews or even other player’s crews (ranking via some kind of in-game organisation or even bounties and notoriety etc), analogous to “high-score” i guess
various challenges or gauntlets for the crew to participate in


### Environment
base world (a planet you can revisit in order to buy/sell, access missions and quests)
procedural “space cells” (instances of areas in space that action takes place. These can contain friendly or hostile NPCs or general points of interest)
space cells as nodes linked on a 2D “fast-travel” map. Engines can be upgraded to allow for longer range jumps between nodes

### Dynamic Combat
ship-to-ship combat (you can straight up just dogfight enemies)
player-to-player combat (disabling enemy engines allows for manual boarding, waging electronic warfare can link your on-board teleporters to allow for a surprise teleportation boarding)

### Loot Acquisition 
exploration (eg, from ruins or space stations)
combat (from ship-to-ship encounters, whether you are pirating or someone is attacking you)

## Low Priority Elements
character body customisation (definitely fuck this shit until later)
customisable ship visuals (paint jobs, random trinkets and shit inside the ship)
planetary landing (gotta make sure it’s actually interesting)
possible PVP combat 
drills, sharks, screwdriver hands, turning yourself into a warhammer 40k space marine or anything else Eric will randomly not shut up about

## Design Points
Unity with C#
single scene design: no loading screen during warping to new areas
environmental regeneration script: when you warp, you’ll need to clear the current instance and replace with a new one
player GameObject will possibly need some fiddling with: unity doesnt play nice if the NetworkIdentity and NetworkTransform are not attached to the parent transform
player GameObject will need to be set as child of ship GameObject when on board: this is the simplest way to inherit parent transform, but might not play too nice with uNet and NetworkTransform position inheritance
pilot is either 1). given client authority over the ship GameObject (idk how exactly this works yet, havent played with it as its a relatively new feature) or 2). sends ship movement client Commands (idk if the NetworkTransform on ship GO will auto-update other clients - it should, but if it doesnt, just need a ClientRPC which basically reroutes the Command movements to the clients)
when a ship is generated, attach a volume collider the same shape (or perhaps slightly larger so that you can stay parented while performing outside repairs?), on exiting this you are unparented from the main ship and are freed from gravity (swapping to a zero g control scheme - pretty simple, should just control like a tiny space ship i guess)
player GameObject will require a few scripts: movement, stats/inventory (maybe separate?), network setup etc
fairly simplistic procedural generation: ie, universe expressed as 2D plane of interconnected nodes - jumping from node to node takes an amount of time dependant on ship equipment, and during travel time the players can take part in activities on board the ship but can be interrupted by random events (space loot, pirates, distress call etc)
upon exiting “cruise” mode, the instance generation script should place NPCs and environmental objects into the scene
“handmade” scenes should be entered into the possible generated instances
“handmade” NPCs should be entered into the pool of possible NPC encounters

