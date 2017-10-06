# General Boss and Player API (modules/base.sp)
## methodmap BaseFighter - applies to both bosses and non-bosses
### Properties
```cpp
int userid
```
- returns userid of the player

```cpp
int index
```
- returns entity index of the player

```cpp
int iQueue
```
- get/set the Queue points of a player (this uses the array as backup while saving to cookies)

```cpp
int iPresetType
```
- get/set the preferred boss type of the player (this uses the array as backup while saving to cookies) 

```cpp
int iKills
```
- get/set the amount of kills a player got

```cpp
int iHits
```
- get/set the amount of times a player got hit

```cpp
int iLives
```
- get/set the amount of lives a player gets

```cpp
int iState
```
- get/set the state of a player (this data can mean any kind of state for anything)

```cpp
int iDamage
```
- get/set the damage a player did to a boss

```cpp
int iAirDamage
```
- get/set the damage a player did with the AirStrike weapon

```cpp
int iSongPick
```
- get/set the preferred song/background theme for the player

```cpp
int iHealTarget
```
- gets the index of the patient the medic is healing

```cpp
int iOwnerBoss
```
- gets the entity index of the boss who owns this player (Set this property using the boss' userid)

```cpp
int iUberTarget
```
- get/set the target of a medic's uber, (use userid when setting this property)

```cpp
int bGlow
```
- get/set if a player glows/outlines

```cpp
bool bNearDispenser
```
- gets if a player is near a dispenser

```cpp
bool bIsMinion
```
- get/set if a player is a minion to a boss (use in conjunction with iOwnerBoss so you can identify what boss made this player into a minion).

```cpp
bool bInJump
```
- get/set if a player is jumping

```cpp
bool bNoMusic
```
- get/set if a player can hear the boss music/background theme

```cpp
float flGlowtime
```
- get/set the time when a player is glowing or not (use in conjunction with bGlow)

```cpp
float flLastHit
```
- get/set the last time a player was hit

```cpp
float flLastShot
```
- get/set the last time a player fired/swung their weapon

### Methods
```cpp
public BaseFighter(const int ind, bool uid=false)
```
- constructor for BaseFighter, gives you the option to make an instance using a player's entity index or, if uid is set to true, a player's userid.

```cpp
public void ConvertToMinion(const float time)
```
- converts a player to a minion, automatically sets bIsMinion to true

```cpp
public int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att)
```
- spawns a weapon to a player

```cpp
public int getAmmotable(const int wepslot)
```
- gets the ammo table for a player's weapon in a weapon slot

```cpp
public void setAmmotable(const int wepslot, const int val)
```
- sets the ammo table for a player's weapon in a weapon slot

```cpp
public int getCliptable(const int wepslot)
```
- gets the clip table for a player's weapon in a weapon slot

```cpp
public void setCliptable(const int wepslot, const int val)
```
- sets the clip table for a player's weapon in a weapon slot

```cpp
public int GetWeaponSlotIndex(const int slot)
```
- gets the item index of a weapon by weapon slot

```cpp
public void SetWepInvis(const int alpha)
```
- sets the alpha of a weapon so it can be transparent (255 for no transparent, 0 for completely invisible)

```cpp
public void SetOverlay(const char[] strOverlay)
```
- puts an overlay on a player's screen

```cpp
public void TeleToSpawn(int team = 0)
```
- teleports a player to spawn, depending what team spawn.

```cpp
public void IncreaseHeadCount()
```
- if using demoman swords, increases the head count and applies the buff

```cpp
public void SpawnSmallHealthPack(int ownerteam=0)
```
- spawns a health pack at a player's origin

```cpp
public void ForceTeamChange(const int team)
```
- forces a player to change to a different team

```cpp
public void ClimbWall(const int weapon, const float upwardvel, const float health, const bool attackdelay)
```
- makes a player climb a wall as long the wall is 90 degrees (more or less).

```cpp
public void HelpPanelClass()
```
- sends a help panel to a player telling them about the class and their changes based on what class the player is

## methodmap BaseBoss - derives from BaseFigher, this is the methodmap all bosses build from
### Properties
```cpp
int iHealth
```
- get/set the current health of the boss

```cpp
int iMaxHealth
```
- get/set the maximum health of the boss (primarily used for damage and various calculations)

```cpp
int iType
```
- get/set the Boss type, it's extremely important to set the player's boss type when making them into a boss.

```cpp
int iClimbs
```
- get/set the amount of climbs a boss did (this is for limiting the amount of climbing bosses can do)

```cpp
int iStabbed
```
- get/set the amount of times the individual boss has been stabbed

```cpp
int iMarketted
```
- get/set the amount of times the individual boss has been market gardened

```cpp
int iDifficulty
```
- get/set the difficulty setting of a boss (primarily unused)

```cpp
bool bIsBoss
```
- get/set if a player is a boss.

```cpp
bool bSetOnSpawn
```
- get/set if a player is set to be a boss when they spawn (this is used in conjunction with bIsBoss)

```cpp
bool bUsedUltimate
```
- get/set if a boss used a rare ability, primarily used for abilities like rage that are only useable once but of course, you can always reset it.

```cpp
float flSpeed
```
- get/set the speed of the boss, this is primarily used for health-based movement speed.

```cpp
float flCharge
```
- get/set the right click or crouching ability charge. Depends how you coded your boss so it can charge via right click or crouching.

```cpp
float flRAGE
```
- get/set the rage ability, automatically clamps between 0.0 and 100.0

```cpp
float flKillSpree
```
- this is for getting when a boss has killed a certain amount of people under flKillingSpree's time. Look in bosses/hale.sp to see what I mean.

```cpp
float flWeighDown
```
- get/set the charge for doing the weighdown ability (NOTE: This doesn't actually control the weighdown ability, it's just a separate charge factor to control the weighdown mechanic for bosses)

ALSO NOTE: All the ability and charge properties do not have to be used for what they primarily control but they are aptly named so for the sake of clarity and organization.

You can actually use `flWeighDown` or any others to control a completely different ability.
Or even better, make your own if necessary.
### Methods
```cpp
public BaseBoss(const int ind, bool uid = false)
```
- constructor to make a player as an instance of BaseBoss, works the same as the constructor for BaseFighter see `public BaseFighter(const int ind, bool uid=false)` on how to use.

```cpp
public void ConvertToBoss()
```
- this method sets the bIsBoss property depending what bSetOnSpawn is set to, sets flRAGE to 0.0 and calls _MakePlayerBoss. It's better to use MakeBossAndSwitch.

```cpp
public void GiveRage(const int damage)
```
- generic health based calculated method to give rage to the boss, the formula works as `( damage/sqrt(currentHealth)*4.0 )`. If necessary, you can make your own for your custom bosses

```cpp
public void MakeBossAndSwitch(const int type, bool callEvent)
```
- This function sets bSetOnSpawn to true, sets the boss type based on what `type` is, calls `ConvertToBoss()`, and forces the player to be team switched to BLU. Use this method over `ConvertToBoss()`. New in 1.3.0 Beta - callEvent let's you control if you want MakeBossAndSwitch to call the OnBossSelected event.

```cpp
public void DoGenericStun(const float rageDist)
```
- generic rage stun that's commonly used by many VSH/FF2 bosses but as a function. TODO: add modifiable stun time as argument. `rageDist` specifies the max distance radius, anyone (players, buildings) within the radius will be stunned.


# Gamemode Manager API (modules/gamemode.sp)
## methodmap VSHGameMode - controls the VSH mod and functionality
### Properties
`int iRoundState` - get/set the current Round State of the gamemode. Here's the enum for it.
```c++
enum /* VSH2 Round States */
{
	StateDisabled = -1,
	StateStarting = 0,
	StateRunning = 1,
	StateEnding = 2,
};
```

`int iSpecial` - get/set the predetermined boss type to be used when a player becomes a boss (this is overrode if the player set their boss OR if the admin used the set special commands to forcefully change it. If iSpecial is -1, then it'll pick a random boss between 0 and MAXBOSS define)

`int iPlaying` - gets the amount of LIVING, non-Boss players

`int iHealthBar` - get/set the healthbar entity index (please don't touch this unless you know what you're doing)

`int iHealthBarState` - get/set the state of the healthbar which usually just changes its color...

`int iHealthBarPercent` - get/set the percentage byte of the health bar from 0 to 255, setting the health bar automatically clamps the value between 0 and 255 so you can set it with unsafe numbers if you want.

`int iTotalMaxHealth` - get/set the Total Max health for all current bosses.

`int iTimeLeft` - get/set the time left for the last player showdown timer.

`int iRoundCount` - get/set the amount of rounds that have been played

`int iHealthChecks` - get/set the amount of times players have used the Check Health command.

`int iCaptures` - get/set the amount of times the Arena control point has been captured.

`bool bSteam` - if steam tools is included and enabled, get/set if the plugin should use Steam (this is mainly for setting the game server's description to something else)

`bool bTF2Attribs` - if TF2Attributes is included and compiled with VSH2, this gets/sets if the plugin will use TF2Attributes natives.

`bool bPointReady` - get/set if the control point is ready.

`bool bMedieval` - get/set if Medieval Mode VSH2 is enabled.

`float flHealthTime` - get/set the last time a health check was performed.

`float flMusicTime` - get/set the amount of time a song is (this is for setting how long background music is)

`BaseBoss hNextBoss` - get/set the handle of a BaseBoss instance to be the next chosen boss player (ALWAYS CHECK IF THIS IS 0): NOTE: THIS IS NOT A REAL HANDLE TYPE.

### Methods
`public BaseBoss GetRandomBoss(const bool balive)` - gets a random boss and allows you to get a living or dead boss

`public BaseBoss GetBossByType(const bool balive, const int type)` - this is the same as `GetRandomBoss` but it allows you to also get a random boss by type.

`public void CheckArena(const bool type)` - presets the Arena control point enable time.

`public BaseBoss FindNextBoss()` - gets the player that will become the next boss via queue points.

`public int CountMinions(const bool balive)` - counts all players that have bIsMinion set to true and allows you to count living or dead.

`public int CountBosses(const bool balive)` - same as CountMinions but for bosses, you check if you want to count only living bosses.

`public int GetTotalBossHealth()` - returns the total current boss health of each individual boss.

`public void SearchForItemPacks()` - scans the map for ammo and health packs to replace and if there's none, it'll spawn health and ammo packs in the player spawn.

`public void UpdateBossHealth()` - self explanatory, gets the total boss health and does a percentage calculation between 0 and 255 and sets the healthbar based on that.

`public void GetBossType()` - sets the next boss type for the new round. This is only called in `RoundStart` event