#General Boss and Player API (modules/base.sp)
##methodmap BaseFighter - applies to both bosses and non-bosses
### Properties
`int userid` - returns userid of the player

`int index` - returns entity index of the player

`int iQueue` - get/set the Queue points of a player (this uses the array as backup while saving to cookies)

`int iPresetType` - get/set the preferred boss type of the player (this uses the array as backup while saving to cookies) 

`int iKills` - get/set the amount of kills a player got

`int iHits` - get/set the amount of times a player got hit

`int iLives` - get/set the amount of lives a player gets

`int iState` - get/set the state of a player (this data can mean any kind of state for anything)

`int iDamage` - get/set the damage a player did to a boss

`int iAirDamage` - get/set the damage a player did with the AirStrike weapon

`int iSongPick` - get/set the preferred song/background theme for the player

`int iHealTarget` - gets the index of the patient the medic is healing

`int iOwnerBoss` - gets the entity index of the boss who owns this player (Set this property using the boss' userid)

`int iUberTarget` - get/set the target of a medic's uber, (use userid when setting this property)

`int bGlow` - get/set if a player glows/outlines

`bool bNearDispenser` - gets if a player is near a dispenser

`bool bIsMinion` - get/set if a player is a minion to a boss (use in conjunction with iOwnerBoss so you can identify what boss made this player into a minion).

`bool bInJump` - get/set if a player is jumping

`bool bNoMusic` - get/set if a player can hear the boss music/background theme

`float flGlowtime` - get/set the time when a player is glowing or not (use in conjunction with bGlow)

`float flLastHit` - get/set the last time a player was hit

`float flLastShot` - get/set the last time a player fired/swung their weapon

### Methods
`public BaseFighter(const int ind, bool uid=false)` - constructor for BaseFighter, gives you the option to make an instance using a player's entity index or, if uid is set to true, a player's userid.

`public void ConvertToMinion(const float time)` - converts a player to a minion, automatically sets bIsMinion to true

`public int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att)` - spawns a weapon to a player

`public int getAmmotable(const int wepslot)` - gets the ammo table for a player's weapon in a weapon slot

`public void setAmmotable(const int wepslot, const int val)` - sets the ammo table for a player's weapon in a weapon slot

`public int getCliptable(const int wepslot)` - gets the clip table for a player's weapon in a weapon slot

`public void setCliptable(const int wepslot, const int val)` - sets the clip table for a player's weapon in a weapon slot

`public int GetWeaponSlotIndex(const int slot)` - gets the item index of a weapon by weapon slot

`public void SetWepInvis(const int alpha)` - sets the alpha of a weapon so it can be transparent (255 for no transparent, 0 for completely invisible)

`public void SetOverlay(const char[] strOverlay)` - puts an overlay on a player's screen

`public void TeleToSpawn(int team = 0)` - teleports a player to spawn, depending what team spawn.

`public void IncreaseHeadCount()` - if using demoman swords, increases the head count and applies the buff

`public void SpawnSmallHealthPack(int ownerteam=0)` - spawns a health pack at a player's origin

`public void ForceTeamChange(const int team)` - forces a player to change to a different team

`public void ClimbWall(const int weapon, const float upwardvel, const float health, const bool attackdelay)` - makes a player climb a wall as long the wall is 90 degrees (more or less).

`public void HelpPanelClass()` - sends a help panel to a player telling them about the class and their changes based on what class the player is

##methodmap BaseBoss - derives from BaseFigher, this is the methodmap all bosses build from
###Properties
`int iHealth` - get/set the current health of the boss

`int iMaxHealth` - get/set the maximum health of the boss (primarily used for damage and various calculations)

`int iType` - get/set the Boss type, it's extremely important to set the player's boss type when making them into a boss.

`int iClimbs` - get/set the amount of climbs a boss did (this is for limiting the amount of climbing bosses can do)

`int iStabbed` - get/set the amount of times the individual boss has been stabbed

`int iMarketted` - get/set the amount of times the individual boss has been market gardened

`int iDifficulty` - get/set the difficulty setting of a boss (primarily unused)

`bool bIsBoss` - get/set if a player is a boss.

`bool bSetOnSpawn` - get/set if a player is set to be a boss when they spawn (this is used in conjunction with bIsBoss)

`bool bUsedUltimate` - get/set if a boss used a rare ability, primarily used for abilities like rage that are only useable once but of course, you can always reset it.

`float flSpeed` - get/set the speed of the boss, this is primarily used for health-based movement speed.

`float flCharge` - get/set the right click or crouching ability charge. Depends how you coded your boss so it can charge via right click or crouching.

`float flRAGE` - get/set the rage ability, automatically clamps between 0.0 and 100.0

`float flKillSpree` - this is for getting when a boss has killed a certain amount of people under flKillingSpree's time. Look in bosses/hale.sp to see what I mean.

`float flWeighDown` - get/set the charge for doing the weighdown ability (NOTE: This doesn't actually control the weighdown ability, it's just a separate charge factor to control the weighdown mechanic for bosses)

ALSO NOTE: All the ability and charge properties do not have to be used for what they primarily control but they are aptly named so for the sake of clarity and organization.

You can actually use `flWeighDown` or any others to control a completely different ability.
Or even better, make your own if necessary.
###Methods
`public void ConvertToBoss()` - this method sets the bIsBoss property depending what bSetOnSpawn is set to, sets flRAGE to 0.0 and calls _MakePlayerBoss. It's better to use MakeBossAndSwitch.

`public void GiveRage(const int damage)` - generic health based calculated method to give rage to the boss, the formula works as `( damage/sqrt(currentHealth)*4.0 )`. If necessary, you can make your own for your custom bosses

`public void MakeBossAndSwitch(const int type)` - This function sets bSetOnSpawn to true, sets the boss type based on what `type` is, calls `ConvertToBoss()`, and forces the player to be team switched to BLU. Use this method over `ConvertToBoss()`.