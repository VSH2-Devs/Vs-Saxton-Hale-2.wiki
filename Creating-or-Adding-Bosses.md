# Intro
Creating or adding bosses is tricky but (compared to VSH1) it's not difficult.

There are three major files that need to be edited in order to add your boss...

`bosses.sp`
`handler.sp`
and `myboss.sp`

myboss.sp is your boss source file that contains the boss' logic and mechanics.

The first step necessary is to add your boss source file into the 'bosses' folder.

After that, include your boss source file in bosses.sp.


# Creating and Setting up your boss source file

The first step to setting up and creating your new boss is making sure you have all the files, their file paths, and downloads ready.

For the actual coding part, you first need to create a methodmap that will handle your boss' logic and mechanics.
In the code, we MUST have our new boss methodmap inherit from BaseBoss in order to have all of our basic boss mechanics and logic like rage, speed, ability charging, etc.
```c++
methodmap CMyBoss < BaseBoss
{
	public CMyBoss(const int ind, bool uid=false)
	{
		return view_as< CMyBoss >( BaseBoss(ind, uid) );
	}
}
```

If your boss will have custom abilities that BaseBoss doesn't provide for, you can always make your own properties and methods special for your custom boss only.

One very necessary function that's needed in your boss source file is a casting function.
example
```c++
public CMyBoss ToCMyBoss (const BaseBoss guy)
{
	return view_as< CMyBoss >(guy);
}
```
The purpose of this function is to cast the BaseBoss objects to your boss' methodmap class.

Lastly, if you'd like your boss to be in the set boss menu.
you should add a boss menu function like so.
```c++
public void AddMyBossToMenu ( Menu menu )
{
	menu.AddItem("x", "My Boss");
}
```
PLEASE REMEMBER TO SET THE 'x' TO YOUR BOSS' BOSS ID OR ELSE IT WON'T WORK.

# Adding functionality to your Boss
Assuming you've finished up your boss methodmap and source file, then we're ready to make the plugin use our new boss!

The 1st step, as mentioned in the intro, is to include our boss source file in bosses.sp so that it'll compile into the overall plugin.
Example.
```c++
#include "modules/base.sp"	/* DO NOT DELETE/MODIFY THIS LINE */
#include "modules/forwards.sp"
#include "modules/gamemode.sp"
VSHGameMode gamemode;
/* VSHGameMode Singleton that controls the game state of the mod
Had to place it here because methodmaps can't be forward declared (yet) and neither can methodmap properties
*/

#include "modules/bosses/hale.sp"
#include "modules/bosses/vagineer.sp"
#include "modules/bosses/cbs.sp"
#include "modules/bosses/hhh.sp"
#include "modules/bosses/bunny.sp"
#include "modules/bosses/plague.sp"
#include "modules/bosses/myboss.sp"  //add to the end of the file for the sake of organization. Example
```

Our last step and most busy one of all is adding the boss functionality.

Open up handler.sp and add your boss' Boss ID to the enum
```c++
enum { /* Bosses */	/* When you add custom Bosses, add to the anonymous enum as the Boss' ID */
	Hale = 0,
	Vagineer = 1,
	CBS = 2,
	HHHjr = 3,
	Bunny = 4,
	PlagueDoc = 5,
	MyBoss = 6,  // MyBoss has the Boss ID of 6
};
#define MAXBOSS		MyBoss + (g_hPluginsRegistered.Length)	// When adding new bosses, increase the MAXBOSS define for the newest boss id
// In this example, I increased MAXBOSS to 6 to accomodate MyBoss into the Boss Selection logic.
```

The only thing left I can tell you is to add in your boss logic to each of the Manager Functions accordingly but I'll leave you with one last example of how to edit correctly.

```c++
public void ManageBossHelp(const BaseBoss base)
{
	switch ( base.iType ) {
		case -1: {}
		case Hale:		ToCHale(base).Help();
		case Vagineer:		ToCVagineer(base).Help();
		case CBS:		ToCChristian(base).Help();
		case HHHjr:		ToCHHHJr(base).Help();
		case Bunny:		ToCBunny(base).Help();
		case PlagueDoc:		ToCPlague(base).Help();
		case MyBoss:		ToCMyBoss(base).Help();
	}
}
```
# Testing/Debugging your Boss
Assuming you'd finished the boss source file, included it, and the plugin compiled successfully, VSH2 comes with a few admin/super user commands that aid in debugging.

One example is the Boss Type forcing command that has many different command names.
```c++
	RegAdminCmd("sm_setspecial", SetNextSpecial, ADMFLAG_GENERIC);
	RegAdminCmd("sm_halespecial", SetNextSpecial, ADMFLAG_GENERIC);
	RegAdminCmd("sm_hale_special", SetNextSpecial, ADMFLAG_GENERIC);
	RegAdminCmd("sm_bossspecial", SetNextSpecial, ADMFLAG_GENERIC);
	RegAdminCmd("sm_boss_special", SetNextSpecial, ADMFLAG_GENERIC);
	RegAdminCmd("sm_ff2special", SetNextSpecial, ADMFLAG_GENERIC);
	RegAdminCmd("sm_ff2_special", SetNextSpecial, ADMFLAG_GENERIC);
```
I personally use hale_special but it is entirely up to you.

The way the command works is that you use your chosen command name and the Boss ID. This basically forces the next boss player to become the boss type of mentioned boss ID.

Example is that Vagineer's boss ID is 1; thus if we want the next player to forcefully become the Vagineer, we do "sm_hale_special 1". This allows you to trial and debug the boss without having the plugin apply it normally like the other default bosses. This assumes you didn't update the `MAXBOSS` define though.