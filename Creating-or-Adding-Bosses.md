#Intro
Creating or adding bosses is tricky but (compared to VSH1) it's not difficult.

There are three major files that need to be edited in order to add your boss...

bosses.sp
handler.sp
and myboss.sp

myboss.sp is your boss source file that contains the boss' logic and mechanics.

The first step necessary is to add your boss source file into the 'bosses' folder.

After that, include your boss source file in bosses.sp.


#Creating and Setting up your boss source file

The first step to setting up and creating your new boss is making sure you have all the files, their file paths, and downloads ready.

For the actual coding part, you first need to create a methodmap that will handle your boss' logic and mechanics.
In the code, we MUST have our new boss methodmap inherit from BaseBoss in order to have all of our basic boss mechanics and logic like rage, speed, ability charging, etc.
```java
methodmap CMyBoss < BaseBoss
{
	public CMyBoss(const int ind, bool uid = false)
	{
		if (uid)
			return view_as< CMyBoss >( BaseBoss(ind, true) );
		return view_as< CMyBoss >( BaseBoss(ind) );
	}
}
```

If your boss will have custom abilities that BaseBoss doesn't provide for, you can always make your own properties and methods special for your custom boss only.

One very necessary function that's needed in your boss source file is a casting function.
example
```java
public CMyBoss ToCMyBoss (const BaseBoss guy)
{
	return view_as< CMyBoss >(guy);
}
```
The purpose of this function is to cast the BaseBoss objects to your boss' methodmap class.

Lastly, if you'd like your boss to be in the set boss menu.
you should add a boss menu function like so.
```java
public void AddMyBossToMenu ( Menu& menu )
{
	menu.AddItem("x", "My Boss");
}
```
PLEASE REMEMBER TO SET THE 'x' TO YOUR BOSS' BOSS ID OR ELSE IT WON'T WORK.