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
`public void ConvertToMinion(const float time)` - converts a player to a minion

`public int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att)`

`public int getAmmotable(const int wepslot)`

`public void setAmmotable(const int wepslot, const int val)`

`public int getCliptable(const int wepslot)`

`public void setCliptable(const int wepslot, const int val)`

`public int GetWeaponSlotIndex(const int slot)`

`public void SetWepInvis(const int alpha)`

`public void SetOverlay(const char[] strOverlay)`

`public void TeleToSpawn(int team = 0)`

`public void IncreaseHeadCount()`

`public void SpawnSmallHealthPack(int ownerteam=0)`

`public void ForceTeamChange(const int team)`

`public void ClimbWall(const int weapon, const float upwardvel, const float health, const bool attackdelay)`

`public void HelpPanelClass()`