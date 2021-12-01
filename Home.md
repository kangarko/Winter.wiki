Hello and welcome to the Winter Wikipedia! At this time the documentation to Winter has been lost, until it is recovered back again please open the ticket if you have any questions or want to report a problem, and we will help you out!

# Basics

## Compatibility
Winter requires Minecraft 1.7.10 to 1.17.1 and everything in between. (This may be out of date, please check our official marketplace link(s) for up to date compatibility information).

## Installation
Simply drop Winter to your plugins/ folder and restart. Do not use PlugMan and do not /reload.

## Permissions
There are basic "winter.command.X" permissions for "/winter" subcommand, their names are equal to the subcommand name, such as "winter.command.snow" for "/winter snow". In addition, there are following perms:

* winter.chest.gift - Access gift chests (see below).
* winter.chest.dated - Access dated chests (see below).
* winter.chest.timed - Access timed chests (see below).
* winter.chest.admin - Break chests from other players and bypass restrictions.

## Shortening commands
Please see commands.yml in your root server folder if you want to make a "/snow" command run "/winter snow" and create a shortcut there.

# Chests

## Gift Chests
Create lootable chests for other players. Great for leaving gifts or events.

> To place a sign on a chest, place the chest, then place a sign directly on it by holding SHIFT, then right clicking.

### 1. Public Gift Chest

Everyone can loot the chest.

Format: Write [Gift] on the first sign line, leave other lines empty.

````
[Gift]
empty
empty
empty
````

### 2. Private Gift Chest

Only the given 1-3 players can loot the chest.

Format: Write [Gift] on the first sign line, and put player names who should access the chest. Leave other lines empty if youi only wnat 1 or 2 players to access it. In the example below, "kangarko", "Secondplayer" and "Thirdplayer" can access the chest.

````
[Gift]
kangarko
Secondplayer
Thirdplayer
````

## Dated Chests

This chest is only available during the given period. It is "infinite", so it does not lose its items when looted by players. It shows the same items for every player.

Each unique player can however loot the chest only once.

There are four ways to create a Dated Chest:

1. WHOLE DAY: Place [Dated] on the first line and then month and day in the DD.MM format on the second line. Leave other sign lines empty. This chest will only be available during the given day in the given month.

````
[Dated]
24.12
empty
empty
````

2. TIME IN A DAY: Similar to above, but specify the time in hours and seconds in the HH:SS format, when the chest should be accessible in the given day. Leave the forth line empty.

````
[Dated]
24.12
17:00-20:00
empty
````

3. DATE RANGE: See 1), however place two dates here separated by "-" to make the chest accessible between the given days, including the given days. Leave 3rd and 4th lines empty.

````
[Dated]
25.12-26.12
empty
empty
````

4. DATE RANGE WITH TIME: See 2) and 3). Makes chest accessible between (and including on) the given days, but only with the given time range. Leave 4th line empty.

````
[Dated]
25.12-26.12
18:00-19:00
empty
````

## Timed Chest

Infinite chest that can be looted over and over again, but players must wait the given duration between each opens. There are two kinds of timed chests:

1. Unlimited: Place [Timed] on the first line, then a date interval such as "60m" for 60 minutes or "20s" for 20 seconds, denoting how long the player must wait before opening the chest again. Leave 3rd and 4th lines empty.

````
[Timed]
60m
empty
empty
````

2. Limited: This chest can only be used a limited amount of times and the player must wait the given period between each time opening it. Specify the amount of opens on the 3rd line. Leave the 4th line empty.

The example below creates a chest that can be open three times by each player, with a day's pause between each loot.

````
[Timed]
24h
3
empty
````