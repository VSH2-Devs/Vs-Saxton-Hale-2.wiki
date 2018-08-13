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
public void PlagueDoc_OnBossThink(const VSH2Player boss)
{
	int client = boss.index;
	if( !IsPlayerAlive(client) or boss.GetProperty("iBossType") != g_iSubpluginID )
		return;
	// execute our boss' think code here!
}
public void OnAllPluginsLoaded()
{
	g_iSubpluginID = VSH2_RegisterPlugin("my_boss_name_here");
	if (!VSH2_HookEx(OnBossThink, MyBoss_OnBossThink))
		LogError("Error loading OnBossThink forwards for MyBoss subplugin.");
}
```
In the above example, we use `VSH2_HookEx` to make sure that the hook was successful; you could simply use `VSH2_Hook` but it's nice to be safe at times! As you can see in the above example, we created our boss think forward function and hooked it to `OnBossThink`, now every time the boss think function runs, our think function will be called!