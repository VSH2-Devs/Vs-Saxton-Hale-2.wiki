# Overview
Usually, VSH2 handles boss health calculations as well as the health calculation for multi-bosses. Boss health calculation is handled the same way FF2 does for clarity: Using a familiar boss health formula and then dividing it amongst bosses based on the amount of bosses.

## Boss Health Formula
Boss' health formula is as follows...

`round( ( (a+b) * (b-c) )^d)+x ) / y`

This formula is better represented by the stock function `CalcBossHealth`

```cpp
stock int CalcBossHealth(const float initial, const int playing, const float subtract, const float exponent, const float additional)
{
	return RoundFloat( Pow((((initial)+playing)*(playing-subtract)), exponent)+additional );
}
```

and is fully utilized in `ArenaRoundStart` event...

`boss.iMaxHealth = CalcBossHealth(760.8, gamemode.iPlaying, 1.0, 1.0341, 2046.0) / (bosscount);`

## Changing/Overriding Boss Health
As VSH2 was designed to do, you have full control over every boss' individual data, that includes health and max health!

The preferred way to override boss health for the round is through the event function `ManageMessageIntro`.

`ManageMessageIntro`'s purpose is to announce the health amount of all the bosses to the red players and then set the VSH Gamestate to active.

Here's how the health messaging works...
```cpp
	int i;
	BaseBoss base;
	int len = bosses.Length;
	for (i=0 ; i<len ; ++i) { //for (i=0 ; i<34 ; ++i) {
		base = bosses.Get(i);
		if ( base == view_as< BaseBoss >(0) )
			continue;
		switch ( base.iType ) {
			case -1: {}
			case Hale:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become Saxton Hale with %i Health", gameMessage, base.index, base.iHealth);
			case Vagineer:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become the Vagineer with %i Health", gameMessage, base.index, base.iHealth);
			case CBS:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become the Christian Brutal Sniper with %i Health", gameMessage, base.index, base.iHealth);
			case HHHjr:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Horseless Headless Horsemann Jr. with %i Health", gameMessage, base.index, base.iHealth);
			case Bunny:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Easter Bunny with %i Health", gameMessage, base.index, base.iHealth);
			case PlagueDoc:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Plague Doctor with %i Health", gameMessage, base.index, base.iHealth);
			case CapnKinky:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become Captain Kinky with %i Health", gameMessage, base.index, base.iHealth);
			case Trolldier:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Trolldier with %i Health", gameMessage, base.index, base.iHealth);
		}
	}
	SetHudTextParams(-1.0, 0.2, 10.0, 255, 255, 255, 255);
	for (i=MaxClients ; i ; --i) {
		if ( IsValidClient(i) )
			ShowHudText(i, -1, "%s", gameMessage);
			//PrintCenterTextAll(gameMessage);
	}
```

If you have a boss that requires its health to be overridden, it's (obviously) best to change the health during the boss array loop when it's checking each type of boss and assigning the health message string.

Example, let's say we had a boss that has the total health of ALL players! Let's say red team has 20 players that are all soldiers! (200 x 20 = 4000)

thus, we'd modify the above code like so...

```cpp
	int i;
	BaseBoss base;
	int len = bosses.Length;
	for (i=0 ; i<len ; ++i) { //for (i=0 ; i<34 ; ++i) {
		base = bosses.Get(i);
		if ( base == view_as< BaseBoss >(0) )
			continue;
		switch ( base.iType ) {
			case -1: {}
			case CustomBoss: {
				base.iMaxHealth = 0;
				for( int n=MaxClients ; n ; n-- ) {
					if( !IsClientValid(n) ) // defined in vsh2.sp
						continue;
					// don't copy boss health or self!
					// check for minions possibly?
					else if( !IsPlayerAlive(n) or IsClientObserver(n) or BaseBoss(n).bIsBoss )
						continue;
					base.iMaxHealth += GetEntProp(n, Prop_Data, "m_iMaxHealth");
				}
				// set boss health to new calculation!
				base.iHealth = base.iMaxHealth;
				Format(gameMessage, MAXMESSAGE, "%s\n%N has become Custom Boss with %i Health", gameMessage, base.index, base.iHealth);
			}
			case Hale:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become Saxton Hale with %i Health", gameMessage, base.index, base.iHealth);
			case Vagineer:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become the Vagineer with %i Health", gameMessage, base.index, base.iHealth);
			case CBS:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become the Christian Brutal Sniper with %i Health", gameMessage, base.index, base.iHealth);
			case HHHjr:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Horseless Headless Horsemann Jr. with %i Health", gameMessage, base.index, base.iHealth);
			case Bunny:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Easter Bunny with %i Health", gameMessage, base.index, base.iHealth);
			case PlagueDoc:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Plague Doctor with %i Health", gameMessage, base.index, base.iHealth);
			case CapnKinky:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become Captain Kinky with %i Health", gameMessage, base.index, base.iHealth);
			case Trolldier:	Format(gameMessage, MAXMESSAGE, "%s\n%N has become The Trolldier with %i Health", gameMessage, base.index, base.iHealth);
		}
	}
	SetHudTextParams(-1.0, 0.2, 10.0, 255, 255, 255, 255);
	for (i=MaxClients ; i ; --i) {
		if ( IsValidClient(i) )
			ShowHudText(i, -1, "%s", gameMessage);
	}
```