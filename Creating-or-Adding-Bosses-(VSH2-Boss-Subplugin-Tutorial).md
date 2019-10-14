# Intro
VSH2 was designed and structured for easily adding/modifying bosses. VSH2 gives you the option to add/modify bosses INTERNALLY to the core plugin OR you could take advantage of VSH2's API to create bosses as subplugins!

The benefits to creating bosses as subplugins is that having your boss code separate from the VSH2 plugin allows you a different type of flexibility from internally coding your bosses. Through the use of VSH2's advanced forward system and API, you can still have the power to create unique bosses.

**This tutorial assumes that you've already read or at least know some of** [VSH2's API](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/wiki/VSH-2-API-Reference#general-boss-and-player-api-modulesbasesp). **Not all of the API internal to VSH2 is available to subplugins, remember this**.

# Getting Started
Creating a subplugin for VSH2, whether it's a boss or some other type of subplugin, all subplugins must include `vsh2.inc`

```c
#include <sourcemod>
#include <vsh2>
```
For subplugins to work properly, you cannot use `OnPluginStart` but you must use `OnAllPluginsLoaded`, this is so we can make sure that VSH2 itself has already been loaded. It's also important that 
```c
int g_iSubpluginID;
public void OnAllPluginsLoaded()
{
	g_iSubpluginID = VSH2_RegisterPlugin("my_boss_name");
}
```
Inside `OnAllPluginsLoaded`, if you are creating specifically a boss subplugin, you must register it using `VSH2_RegisterPlugin`, otherwise you still need to load VSH2 Hooks for the subplugin which is coming up next. Note that we have a global `g_iSubpluginID`, this is because `VSH2_RegisterPlugin` returns the runtime ID that is assigned to the subplugin!

## Hooking Functions to the Subplugin
The important infrastructure to making your subplugin work, whether it's a boss or not, is you need to hook specific forwards for use. This method is exactly the same as hooking SDKHooks functions.

The available forwards that you can hook is:
```c
enum { // VSH2 Function Hook Types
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
};
```
To hook to a function, we use the `VSH2_Hook`/`VSH2_Unhook` functions in the API.
```c
// Use hooktype enum on these.
native void VSH2_Hook(const int callbacktype, VSH2HookCB callback);
native bool VSH2_HookEx(const int callbacktype, VSH2HookCB callback);

native void VSH2_Unhook(const int callbacktype, VSH2HookCB callback);
native bool VSH2_UnhookEx(const int callbacktype, VSH2HookCB callback);
```
Within our example boss plugin, let's say we wanted to hook `OnBossThink` for whatever reason.

We look at `VSH2HookCB` for the typeset that `OnBossThink` uses:
```c
	/*
		OnBossSelected
		OnBossThink
		...
		OnLastPlayer - Player is a random boss in this case.
	*/
	function void (const VSH2Player Player);
```
So to use `OnBossThink`, we need to implement a function that follows the typeset function signature for `OnBossThink`.

```c
int g_iSubpluginID;
public void MyBoss_OnBossThink(const VSH2Player boss)
{
	int client = boss.index;
	if( !IsPlayerAlive(client) || boss.GetPropInt("iBossType") != g_iSubpluginID )
		return;
	/// execute our boss' think code here!
}
public void OnAllPluginsLoaded()
{
	g_iSubpluginID = VSH2_RegisterPlugin("my_boss_name_here");
	if (!VSH2_HookEx(OnBossThink, MyBoss_OnBossThink))
		LogError("Error loading OnBossThink forwards for MyBoss subplugin.");
}
```
In the above example, we use `VSH2_HookEx` to make sure that the hook was successful; you could simply use `VSH2_Hook` but it's nice to be safe at times! As you can see in the above example, we created our boss think forward function and hooked it to `OnBossThink`, now every time the boss think function runs, our think function will be called!

## VSH2Player Methodmap
Like I said in the beginning, not all of the internal VSH2 API is exposed through natives. Have a look at the [vsh2.inc](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/blob/develop/addons/sourcemod/scripting/include/vsh2.inc) to have a complete look at the VSH2 External API.

```java
public native VSH2Player(const int index, bool userid=false);
property int userid
property int index

public native int GetPropInt(const char prop_name[64]);
public native float GetPropFloat(const char prop_name[64]);
public native any GetPropAny(const char prop_name[64]);

public native bool SetPropInt(const char prop_name[64], int value);
public native bool SetPropFloat(const char prop_name[64], float value);
public native bool SetPropAny(const char prop_name[64], any value);
```

### VSH2Player::GetPropX & VSH2Player::SetPropX
Very important are the property getters and setters, these two methods are obviously used to obtain internal data information concerning a fighter or a Boss. Here's a list of the exposed properties that can be used and/or modified from your boss subplugins!

If needed, [you can manually look at the include file](https://github.com/VSH2-Devs/Vs-Saxton-Hale-2/blob/develop/addons/sourcemod/scripting/include/vsh2.inc).

```java
/// Player/Minion Oriented Properties.
property int iQueue
property int iPresetType
property int iLives
property int iState
property int iDamage
property int iAirDamage
property int iSongPick
property int iOwnerBoss	/// this is a userid
property int iUberTarget	/// this is a userid
property int bGlow		/// use like a bool
property bool bIsMinion
property bool bInJump
property float flGlowtime
property float flLastHit
property float flLastShot

/// Boss Oriented Properties.
property int iHealth
property int iMaxHealth
property int iBossType
property int iClimbs
property int iStabbed
property int iMarketted
property int iDifficulty
property bool bUsedUltimate	/// Not an overwatch reference lol; purpose is for a use-once ability but you can reset it
property bool bSuperCharge   /// purpose is for super-duper jump, can be repurposed.
property float flSpeed	/// if your boss needs a set amount of speed, use this obviously
property float flCharge
property float flRAGE
property float flKillSpree
property float flWeighDown
```
### Exposed Methods
```java
/// Player/Minion oriented natives.
public native void ConvertToMinion(const float spawntime);
public native int SpawnWeapon(char[] name, const int index, const int level, const int qual, char[] att);
public native int GetWeaponSlotIndex(const int slot);
public native void SetWepInvis(const int alpha);
public native void SetOverlay(const char[] strOverlay);
public native void TeleToSpawn(int team=0);
public native void IncreaseHeadCount();
public native void SpawnSmallHealthPack(int ownerteam=0);
public native void ForceTeamChange(const int team);
public native bool ClimbWall(const int weapon, const float upwardVel, const float health, const bool attackdelay);
public native void HelpPanelClass();
public native int GetAmmoTable(const int wepslot);
public native void SetAmmoTable(const int wepslot, const int amount);
public native int GetClipTable(const int wepslot);
public native void SetClipTable(const int wepslot, const int amount);

public native int GetHealTarget();
public native bool IsNearDispenser();
public native bool IsInRange(const int target, const float dist, bool pTrace=false);
public native void RemoveBack(int[] indices, const int len);
public native int FindBack(int[] indices, const int len);
public native int ShootRocket(bool bCrit=false, float vPosition[3], float vAngles[3], const float flSpeed, const float dmg, const char[] model, bool arc=false);
	
/// Boss Oriented natives
public native void ConvertToBoss();
public native void GiveRage(const int damage);
public native void MakeBossAndSwitch(const int type, const bool callEvent);
public native void DoGenericStun(const float rageDist);
public native void RemoveAllItems();

/// MAX_BOSS_NAME_SIZE == 64
public native bool GetName(const char buffer[MAX_BOSS_NAME_SIZE]);
public native bool SetName(const char name[MAX_BOSS_NAME_SIZE]);
```