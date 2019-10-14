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