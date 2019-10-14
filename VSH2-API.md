# Enums & Defines
## MAX_BOSS_NAME_SIZE (define)
`64`

## VSH2 Round States (anonymous enum)
```c
StateDisabled = -1,
StateStarting = 0,
StateRunning = 1,
StateEnding = 2,
```

## VSH2 Teams (anonymous enum)
```c
VSH2Team_Unassigned=0,
VSH2Team_Neutral=0,
VSH2Team_Spectator,
VSH2Team_Red,
VSH2Team_Boss
```

## VSH2 Default Bosses (anonymous enum)
```c
VSH2Boss_Hale,
VSH2Boss_Vagineer,
VSH2Boss_CBS,
VSH2Boss_HHHjr,
VSH2Boss_Bunny,
MaxDefaultVSH2Bosses,
```

## Voice Clip Flags (anonymous enum)
```c
VSH2_VOICE_BOSSENT = 1, /// use boss as entity to emit from.
VSH2_VOICE_BOSSPOS = 2, /// use boss position for sound origin.
VSH2_VOICE_TOALL = 4,   /// sound replay to each individual player.
VSH2_VOICE_ALLCHAN = 8, /// if sound replay should use auto sound channel.
VSH2_VOICE_ONCE = 16    /// play a clip once to all. (does not cancel out 'VSH2_VOICE_TOALL')
```

### Convenient Voice Flags Defines
```
VSH2_VOICE_ALL
VSH2_VOICE_ABILITY
VSH2_VOICE_RAGE
VSH2_VOICE_SPREE
VSH2_VOICE_STABBED
VSH2_VOICE_WIN
VSH2_VOICE_LOSE
VSH2_VOICE_INTRO
VSH2_VOICE_LASTGUY
```

## VSH2Player (methodmap)
### Native Properties
#### `userid`
returns userid of the player.

#### `index`
return the bare player index integer.

### Native Methods

```c
int GetPropInt(const char prop_name[64]);
float GetPropFloat(const char prop_name[64]);
any GetPropAny(const char prop_name[64]);

bool SetPropInt(const char prop_name[64], int value);
bool SetPropFloat(const char prop_name[64], float value);
bool SetPropAny(const char prop_name[64], any value);
```

For a list of available properties & more information on the methods, please see [The VSH2 Internal API Reference](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/wiki/VSH-2-Internal-API-Reference#properties).

```c
void ConvertToMinion(const float spawntime);
int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att);
int GetWeaponSlotIndex(const int slot);
void SetWepInvis(const int alpha);
void SetOverlay(const char[] strOverlay);
bool TeleToSpawn(int team=0);
void IncreaseHeadCount();
void SpawnSmallHealthPack(int ownerteam=0);
void ForceTeamChange(const int team);
bool ClimbWall(const int weapon, const float upwardVel, const float health, const bool attackdelay);
void HelpPanelClass();
int GetAmmoTable(const int wepslot);
void SetAmmoTable(const int wepslot, const int amount);
int GetClipTable(const int wepslot);
void SetClipTable(const int wepslot, const int amount);
	
int GetHealTarget();
bool IsNearDispenser();
bool IsInRange(const int target, const float dist, bool pTrace=false);
void RemoveBack(int[] indices, const int len);
int FindBack(int[] indices, const int len);
int ShootRocket(bool bCrit=false, float vPosition[3], float vAngles[3], const float flSpeed, const float dmg, const char[] model, bool arc=false);
	
/// Boss oriented methods
void ConvertToBoss();
void GiveRage(const int damage);
void MakeBossAndSwitch(const int type, const bool callEvent);
void DoGenericStun(const float rageDist);
void RemoveAllItems();
	
bool GetName(const char buffer[MAX_BOSS_NAME_SIZE]);
bool SetName(const char name[MAX_BOSS_NAME_SIZE]);
	
void SuperJump(const float power, const float reset);
void WeighDown(const float reset);
	
/** use the VSH2_VOICE_* flags above. */
void PlayVoiceClip(const char[] voiceclip, const int flags);
```

## VSH2 GameMode Natives
```c
int VSH2GameMode_GetPropInt(const char prop_name[64]);
float VSH2GameMode_GetPropFloat(const char prop_name[64]);
any VSH2GameMode_GetPropAny(const char prop_name[64]);

void VSH2GameMode_SetPropInt(const char prop_name[64], int value);
void VSH2GameMode_SetPropFloat(const char prop_name[64], float value)
void VSH2GameMode_SetPropAny(const char prop_name[64], any value);
```

For the list of properties available from the GameMode manager, please see [The GameMode Manager properties](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/wiki/VSH-2-Internal-API-Reference#properties-2).

```c
VSH2Player VSH2GameMode_FindNextBoss();
VSH2Player VSH2GameMode_GetRandomBoss(const bool IsAlive);
VSH2Player VSH2GameMode_GetBossByType(const bool IsAlive, const int BossType);

int VSH2GameMode_CountMinions(const bool IsAlive);
int VSH2GameMode_CountBosses(const bool IsAlive);
int VSH2GameMode_GetTotalBossHealth();
int VSH2GameMode_GetTotalRedPlayers();
int VSH2GameMode_GetBosses(VSH2Player[] bosses, bool balive);

void VSH2GameMode_SearchForItemPacks();
void VSH2GameMode_UpdateBossHealth();
void VSH2GameMode_GetBossType();

Handle VSH2GameMode_GetHUDHandle();

bool VSH2GameMode_IsVSHMap();
```
For more information on the GameMode native functions, please see the [Internal GameMode Methods](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/wiki/VSH-2-Internal-API-Reference#methods-2).

## General VSH2 Natives
```c
int VSH2_RegisterPlugin(const char plugin_name[64]);
```
- Register's a plugin as a boss module, you do not need to register your plugin to use VSH2's event hooks.
Main focus of this native is to keep a head count of bosses and boss IDs.

```c
native int VSH2_GetMaxBosses();
```
- returns the highest boss ID tracked by the VSH2 plugin, useful to see how many bosses are registered to the core VSH2 module.

```c
native int VSH2_GetRandomBossType(int[] boss_filter, int filter_size=0);
```
- returns a randomly picked boss ID. `boss_filter` is used to exclude any boss ID from the randomization. Useful for trying to get a select pick of boss IDs.

## VSH2 Hook Types (anonymous enum)
```
OnCallDownloads=0,
OnBossSelected,
OnTouchPlayer,
OnTouchBuilding,
OnBossThink,
OnBossModelTimer,
OnBossDeath,
OnBossEquipped,
OnBossInitialized,
OnMinionInitialized,
OnBossPlayIntro,
OnBossTakeDamage,
OnBossDealDamage,
OnPlayerKilled,
OnPlayerAirblasted,
OnTraceAttack,
OnBossMedicCall,
OnBossTaunt,
OnBossKillBuilding,
OnBossJarated,
OnMessageIntro,
OnBossPickUpItem,
OnVariablesReset,
OnUberDeployed,
OnUberLoop,
OnMusic,
OnRoundEndInfo,
OnLastPlayer,
OnBossHealthCheck,
OnControlPointCapped,
OnBossMenu,
OnPrepRedTeam,
OnPlayerHurt,
OnScoreTally,
OnItemOverride,
OnBossDealDamage_OnStomp,
OnBossDealDamage_OnHitDefBuff,
OnBossDealDamage_OnHitCritMmmph,
OnBossDealDamage_OnHitMedic,
OnBossDealDamage_OnHitDeadRinger,
OnBossDealDamage_OnHitCloakedSpy,
OnBossDealDamage_OnHitShield,

OnBossTakeDamage_OnStabbed,
OnBossTakeDamage_OnTelefragged,
OnBossTakeDamage_OnSwordTaunt,
OnBossTakeDamage_OnHeavyShotgun,
OnBossTakeDamage_OnSniped,
OnBossTakeDamage_OnThirdDegreed,
OnBossTakeDamage_OnHitSword,
OnBossTakeDamage_OnHitFanOWar,
OnBossTakeDamage_OnHitCandyCane,
OnBossTakeDamage_OnMarketGardened,
OnBossTakeDamage_OnPowerJack,
OnBossTakeDamage_OnKatana,
OnBossTakeDamage_OnAmbassadorHeadshot,
OnBossTakeDamage_OnDiamondbackManmelterCrit,
OnBossTakeDamage_OnHolidayPunch,

OnBossSuperJump,
OnBossDoRageStun,
OnBossWeighDown,
OnRPSTaunt,
OnBossAirShotProj,
OnBossTakeFallDamage,
OnBossGiveRage,
OnBossCalcHealth,
OnBossTakeDamage_OnTriggerHurt,
OnRedPlayerThink
```

```c
native void VSH2_Hook(const int callbacktype, VSH2HookCB callback);
native bool VSH2_HookEx(const int callbacktype, VSH2HookCB callback);

native void VSH2_Unhook(const int callbacktype, VSH2HookCB callback);
native bool VSH2_UnhookEx(const int callbacktype, VSH2HookCB callback);
```
- self explanatory hook and unhook natives 