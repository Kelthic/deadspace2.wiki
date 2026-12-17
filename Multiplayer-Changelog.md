![Changelogs Image](https://github.com/Kelthic/deadspace2/blob/main/images/changelog.png?raw=true)

## Multiplayer Version 0.0.1.0.0

* Fixed incorrect model visual to unitologist teammates if player joined in mid-game
* Localized and solved network trouble related to users with TUN VPN enabled
* Small server stabilization

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

##  Multiplayer Version 1.1.10.4
This patch is designed to improve stability and make changes to the graphics engine in Dead Space 2. It does not introduce any significant visible changes, but it does improve performance


* **Fixed black objects on Outbreak maps**\
Vents, couple of doors and small things was glitchy and had black look. This is not critical glitch but was unpretty to see in gameplay

* **Fixed multiplayer UI Menu rendering**\
For a long time, the menu had a problem with the UI not displaying correctly, it looked glitchy and pixelated

* **Render Core fixes**\
Porting the Outbreak DLC has introduced a number of issues that the console version did not have. All the changes from DirectX 9.0c, with the console’s custom engine core, have been adapted for Windows, and now many elements within the engine core work perfectly

* **Outbreak DLC Map optimization**\
The ported maps had optimization issues and caused a number of problems for players who did not have high-end PCs. This has been fixed, and the entire logic for rendering the maps from the consoles has been ported to Windows

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.34

* **Small Outbreak maps perfomance enhance**\
Maps have been improved slightly further and are now exactly the same as the console version

* **Lurker camera glitch**\
Сamera was glitched on Lurker, was broken and had been disattached from the necromorph

**New Playable Necromorphs**

**Twitcher**\
*Available only in* **Standart** *and* **Breakthrough**
* **HP**: __200 points__
* **Respawn**: __18 seconds__
* **Common attack**: __8 damage__
* **Sprint speed**: __8 m/s__
* **Acceleration in sprint**: __120°__
* **QTE Grab & Execution damage**: __10,5 HP/s__ (auto) and __2,37 HP__ for pressed button
* **Stasis resist**: __25%__

**Stalker**\
*Available only in* **Standart** *and* **Breakthrough**
* *Note: floor spawn is glitched temporary and do not recommend to use it, only walls vents*
* **HP**: __100 points__
* **Respawn**: __8 seconds__
* **Common attack**: __10 damage__
* **Sprint speed**: __7,85 m/s__
* **Acceleration in sprint**: __30°__
* **Ram ability**: while sprint, target the solder and in close contact press attack button. It will knockback an enemy
* **Ram cooldown**: __3 seconds__
* **Ram damage**: __45 HP__

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.39

**General Fixes**\
*Stalker and Twitcher animation graphs was fixed*
* When stalker dies - ragdoll is controll the whole model by Havok engine
* Blend animation is properly works

**Balance Changes**

**Plasma Cutter**
* Any fire mode increased by 15%

**Pulse Rifle**
* Alt. fire damage increased by 25%
* Intake ammo in alt. fire changed from 10 to 25

**Javelin Gun**
* Alt. fire damage decreased by 20%
* Main fire damage decreased by 15%

**Core Gameplay**

**Team Conditions**
* Friendly-fire increased by 30%
* +50 score for assistance/resque
*  -100 score for team kill

**Player Condition**
* Self-damage increased from 30% to 90%


**Killing Score**
**Kills for Necromorph players**
* 300 XP per kill as a PACK
* 300 XP per kill as a LURKER
* 300 XP per kill as a PUCKER
* 200 XP per kill as a STALKER
* 200 XP per kill as a SPITTER
* 200 XP per kill as a TWITCHER

**Kills for Soldier players**
* 50 for killing a PACK Necromorph player
* 50 for killing a LURKER Necromorph player
* 100 for killing a PUCKER Necromorph player
* 100 for killing a SPITTER Necromorph player
* 150 for killing a STALKER Necromorph player
* 200 for killing a TWITCHER Necromorph player

**Objectives Success**

**Objectives Score**
* 500 for completing the objective
* 100 for assistance to complete the objective

**Necromorphs Changes**

**Twitcher**
* HP changed from 200 to 150
* Sprint speed increased by 1 m/s
* Added slight motion blur shader on spring action
* Stasis resist increased by 50%

**Stalker**
* HP changed from 100 to 300
* Sprint speed increased by 2 m/s
* Legs limbs HP decreased by 25%
* Movement speed at backwards, right and left decreased by 50%

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.79 
Multiplayer is back with new things!

**All progression was reset to level 10 for all users. Statistics were also cleared**

**Accessibility Changes**
* Now outdated versions will get error when try to connect to multiplayer
* Glitch abusing starting with this patch is **prohibited**\
Restriction on multiplayer access will apply not only during the testing phase but also upon release, with no possibility of amnesty

**Global Changes**

* In-game chat returned\
Now you can use chat in matches and talk with people\
Hotkeys:

* Self-mute enabled by default\
Now you can unmute yourself in lobby or keep your microphone is off


`T` - open chat\
`Escape` - close chat\
`TAB` - toggle team chat / global\


**Balance Changes**

**Rivet Gun**
* Primary Fire damage increased by 25%
* Alternate Fire damage increased by 20%

**Pulse Rifle**
* Alternate Fire damage decreased by 35%
* Intake ammo in alt. fire changed from 25 to 15
* Capacity upgrade changed from 55 ammo to 60 ammo

**Core Gameplay**

**Team Conditions**
* +25 score for assistance/rescue as human
* +150 score for assistance/rescue as necromorph

**Killing Score**
**Kills for Necromorph players**
* Now only 300 XP for any type

**Kills for Soldier players**
* Now only 100 XP for any type

**Objectives Success**

**Objectives Score**
* 500 for assistance to complete the objective

**Necromorphs Changes**

**General Changes**
* QTE score was restored and give XP for attempt and successful kill

**Twitcher**
* Total HP changed to 125, with upgrade its equal to 150
* Model changed to be similar with humans
* New QTE execution (from Dead Space 3)

**Stalker**
* Total HP changed to 125, with upgrade its equal to 135
* Ram cooldown changed to 6 seconds
* Sprint cooldown increased to 0.25 seconds

**New Playable Necromorph**

**Divider**\
Slow and really dangerous. Extremely dangerous in QTE\
If 1 divider is alive, nobody can use him before previous divider aren't died
* Total HP: __150__\
Upgrade: __200__
* Damage: __5 hits__ to kill human\
Upgrade: __4 hits__ to kill human
* Stasis resist: __0%__\
Upgrade: increased by __15%__
* Melee speed: __1 hit__ per 1.5 seconds\
Upgrade: __1 hit__ per __1.15__ seconds

**QTE Ability**: use Right Mouse Button to grab human in QTE\
**Cooldown**: 0 second\
**Developer Note**:
> Divider is a tank but he is easy to be knockbacked and avoided. Cooldown should be equal to 0 seconds to make tense and balance more gentle

**Scream Ability**: use `X` on keyboard or `Y` on XInput device to scream\
**Cooldown**: 5 seconds

**New Weapon**

**Revolver**\
Unlock by 14 level
* Damage: __23__\
Upgrade: damage increased by __7 points__
* Ammo capacity: __6__\
Upgrade: ammo capacity increased by __2__
* No alternate fire

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.80 

**NECROMORPH BALANCE**

**Lurker**
* Respawn time: 5 seconds

**Twitcher**
* Respawn time: __7__ seconds
* Standard attack: __7.85__ damage // __8.20__ with upgrade
* Passive ability: can only be knocked down while under the effect of Stasis. Stasis itself does not cause a knockdown
> This change allows the melee Necromorph to survive more effectively. Something that was previously difficult to achieve

**Stalker**
* Respawn time: __8__ seconds
* Standard attack: __20__ damage // __22__ with upgrade
* Passive ability: successful ram attack against a soldier reduces its cooldown from __6__ seconds to __2__ seconds. Cooldown remains __6__ seconds on a miss
* Reworked the exit from wall vents: fixed height alignment and small impulse from vent

**Divider**
* Respawn time: __10__ seconds
* Health: __250__ // __300__ with upgrade
* Standard attack: __40__ damage // __50__ with upgrade
> Divider is very slow and struggles to secure kills, so the decision was made to make it extremely dangerous in close-quarters combat
* Passive ability: cannot be killed upon losing a QTE. Standard health damage can still kill it
* Tongue grab range increased by __30%__

**GENERAL RULES**

* Self-damage from own weapons: 150% multiplier
> This is a necessary measure to prevent grenade spamming at one's own feet

* Damage to allies: 150% multiplier
> A measure addressing grenade spam. Players were endlessly spamming grenades at teammates, completely ruining fair play, as Lurkers and Spitters could not do the same

* Soldiers can apply stasis to allies
> This decision stems from the link to ability spamming. Grenades and Stasis are primary crowd-control tools and must be used strategically

* Necromorph retreating into a vent adds 6 seconds to its respawn timer
> This change was implemented to counter respawn spam, which previously incurred no penalty

* Necromorpsh order on spawn screen was changed: 
Pack - Exploder - Puker -  Lurker - Twitcher - Spitter - Stalker - Divider

**WEAPONS BALANCE**

**Pulse Rifle**
* Adjusted grenade trajectory in "Classic" aiming mode: 12 correction angle
> While this doesn't solve the underlying issue, it makes grenade shots somewhat more accurate

**Rivet Gun**
* Increased limit of active detonatable projectiles from 6 to 16
> Original limit prevented interesting tactical plays with this weapon. Now such plays are possible in live matches
* Decreased primary fire damage by 10%
*  Increased shrapnel damage by 10%

**Line Gun**
* Increased alternate-fire grenade damage by 15%
> Using a timed grenade is very difficult and requires precise timing. Success should yield a truly worthwhile result

**Force Gun**
> Original alt. fire mode was extremely unpleasant and arguably useless. Now, Force Gun can be utilized to its full potential
* Alternate fire damage increased by 20%
* Delay between alternate fire shots increased by 30%

**Plasma Cutter**
> Icon of the entire Dead Space franchise. Despite its fire rate, Cutter was useless in many situations. Now can compete with other weapons in the game
* Damage in both firing modes increased by 10%
* Fire rate decreased by 15%

**NEW NECROMORPH**

**Exploder**
* Health: __75__ // 80 with upgrades
* Respawn time: __3__ seconds.
* Movement: __walk__ and __run__. Sprint and QTE is disabled
* Attack features: 
__LMB__ with sack: sack strike and explosion
Without sack: standard attack dealing __15__ damage
* Explosion: __200__ damage. Radius matches single-player mode
* Passive ability: explosion leaves a zone lasting __10__ seconds: slows soldiers by __50%__ and __prevents sprinting while inside__
* Exploder automatically emits a scream every __15__ seconds to revealing its location
* Upgrades list: Level 12 - +8.5% health // Level 25 - +25% stasis resistance // Level 47 - +25% puddle radius // Level 59 - +15% explosion radius

**FIXES**

* Fixed the keyboard-based activation of the attack QTE, including cases where the interaction key had been remapped

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.81

**NECROMORPH BALANCE**

**Exploder**

- Respawn time: **4 seconds**
- Health: **45 // 55 with upgrade**
- Explosive sack health: **15 // 20 with upgrade**
- Sack explosion radius: **2.25 // 2.60 with upgrade**
- Sack attack animation plays **20% slower**
- Exploder can now spawn only through **wall vents**. Floor vents are unavailable
- Fixed knockdown recovery: the get-up animation must finish before movement becomes available
- Reworked the lingering puddle effect: corrected ground alignment, particle spread and visual scale to match the actual slowing zone
- Puddle duration remains **10 seconds**. Humans inside are slowed by **50%** and cannot sprint

> The puddle should show where the slowdown actually applies, instead of spreading its visual effect far beyond the gameplay area. Its visual correction does not increase the slowing radius

**Divider**

- Health: **275 // 325 with upgrade**
- Tongue grab range increased by a further **40%**
- Get-up animation is restored
> Divider keeps its close-range threat, but has more health and a longer reach to catch soldiers trying to stay just outside its grab

**Twitcher**

- Standard attack: **5.85 damage // 7.65 with upgrade**
> Base melee damage is reduced, his attacks was so speedy

**Stalker**

- A successful ram against a soldier now reduces the cooldown by **3 seconds**
- Sprint becomes available again after either a hit or a miss, independently of the ram cooldown
- Entering sprint does not reset the ram cooldown or allow another ram before it finishes
> Sprint is movement, and ram is an attack. Waiting for the next ram should not prevent Stalker from using its movement speed

**GENERAL RULES**

- Self-damage from own weapons: **115%** multiplier
- Damage to allies: **75%** multiplier
> Both values are reduced from the previous 150%. Shooting at your own feet or into teammates still has consequences, but the penalty is less severe
- Server improvements

**WEAPONS BALANCE**

**Javelin Gun**

- Primary fire uses its vanilla **20 damage** value

**LEVEL PROGRESSION**

- Maximum multiplayer level increased from **60 to 100**
- Levels **1–60** retain their existing XP requirements
- Added a new XP curve for levels **61–100**
- Extended level display in multiplayer menus, match UI and leaderboard, including the three-digit **100**
- Added new rank artwork for the higher levels
- Redistributed higher-level suit rewards to support progression beyond level 60

**NEW SUITS**

- Added **22 additional selectable suits**, including Single Player suits and custom models
- Corrected stretched and squashed portraits to preserve their intended proportions
- **20 previously special-only multiplayer skins** can now be unlocked through normal level progression

**Unlock levels**

- **Level 1:** Advanced Soldier RIG
- **Level 1:** Advanced Soldier RIG v2
- **Level 4:** CEC Engineering Suit
- **Level 9:** Advanced Suit
- **Level 11:** Hazard Engineering Suit
- **Level 16:** Vintage Suit
- **Level 21:** Forged Engineering Suit
- **Level 24:** Heavy-Duty Vintage Suit
- **Level 29:** Arctic Security Suit
- **Level 34:** EVA Grey
- **Level 52:** Elite Engineering Suit
- **Level 55:** SCAF Security Suit
- **Level 58:** Hacker Suit
- **Level 62:** NVG Security Suit
- **Level 64:** Elite Advanced Suit
- **Level 65:** Zealot Advanced Suit
- **Level 69:** EVA Blue
- **Level 72:** Knight Suit
- **Level 75:** Vulture Special Forces Suit
- **Level 76:** Zealot Suit
- **Level 78:** Cage Suit
- **Level 80:** EGSF Tango Beta || (Weller Suit) || 

**MENUS**

- Renamed the main-menu **multiplayer** button to **rig-link**
- Restored **create playgroup** to its actual group-creation function instead of creating a match lobby

## Multiplayer Version 1.1.10.82

**GENERAL**

- Native audio pool has been expanded to 256 MB (more than original 64 MB)
- Improvements to UDP network 
- Improvements to stability

**WEAPON BALANCE**

**Rivet Gun**
- Primary fire damage: __12__
- Alt. fire damage: __10 per individual fragment (not whole trigger)__
- Now deals damage to both allies and the weapon’s owner
> This change was only meant to be activated when the Rivet Gun appeared, but it didn’t work and was only fixed in this patch
- Self-damage multiplier: __15% of total damage per shoot__
- Damage multiplier to allies: __10% of total damage per shoot__

**Pulse Rifle**
- Grenade’s velocity has been increased from 20 to 35 in classic aiming mode

**Javelin Gun**
- Original bug causing the magazine size upgrade didnt worked. Upgrade now provides 6 ammo instead of 5

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.82a

**GENERAL**

* Intercept Restructuring\
Now game mode contain only specified maps to this mode. Contain 4 new maps Team Death Match  like with lore-friendly locations and in-game descriptions.
> Cave, Transit, Church and Shuttlebay based on original single-player maps. They maded to lore-friendly Team Death Match games and give to players lot of new and unique experience

* Intercept Logic\
Now game count total kills in Intercept and the team with the most kills goes wins.

* Item Drop System\
Now Intercept contain game system that will drop items after killed soldier or unitologist - no matter the owner of kill event. Ammo or healthpacks - total and unique random\
> Raw Intercept game mode arent contained that system but new developed system make it possibly special to this TDM like game mode to keep fights tense and more massive

* Custom DAT files compatibility\
Now patches could be released without extra gigabytes sized archive and contain only necessary changes to players
> Before this upgraded game core, development could take lot of size and waste so many time to install new version with hard way. Now its totally gone as for developers, and for players


**FIXES**

* Fixed incorrect descriptions on new maps for Intercept\
Now game contain correct descriptions without cutted lines

* Fixed incorrect entity logic that applies RIG health to deleted player models and cause of crashes\
Now this glitch has gone and should decrease crash amount

* Fixed incorrect model visual in Intercept that was cause of incorrect dismemberment and whole alive model\
Now that fun but annoyed bug was fixed and unitologist its always unitologists and soldiers always soldiers even with custom skins from SP or mods

**NEW MAPS**\
Intercept mode now contain only 4 new maps that was focused on Team Death Match interactions between players

* Cave\
An medium size location featuring various narrow passageways and dark lighting

* Transit\
An setting aboard a moving train that forces players into endless combat

* Church\
An medium size map set in the heart of the Church of Unitology offering a decent amount of room for maneuvering

* Shuttlebay\
An small map with an almost entirely open layout that force players an extremely intense fight

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)

## Multiplayer Version 1.1.10.83

**GENERAL**

* Solar Array Is Back\
Solar Array had an critical issues in Classic game mode. The map was temporary disabled and now it's available again.

* Borderless Mode\
Original game contain only two window modes: fullscreen and border. Now it contain 3rd option: borderless.

* MarkerPatch Is Gone\
Mod has been removed from the RIG-LINK build and is no longer officially supported. Any issues related to MarkerPatch will no longer be addressed by the project's development team.


**IMPROVEMENTS**

* Overhauled Server-Side\
Old infrastructure had a number of issues that had persisted since the very first beta build. There were multiple attempts to fix this, but they were unsuccessful. Consequently, a large portion of the server-side code has been rewritten.

* Migration From Hosting Provider\
Previous hosting provider was highly problematic and restricted certain network functions on their remote servers. The new host is more convenient, practical, and stable.

![Markdown Divider](https://github.com/Kelthic/deadspace2/blob/main/images/md_divider.png)