#General Boss and Player Methodmap API (modules/base.sp)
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
`int iHealth`

`int iMaxHealth`

`int iType`

`int iClimbs`

`int iStabbed`

`int iMarketted`

`int iDifficulty`

`bool bIsBoss`

`bool bSetOnSpawn`

`bool bUsedUltimate`

`float flSpeed`

`float flCharge`

`float flRAGE`

`float flKillSpree`

`float flWeighDown`