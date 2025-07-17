## Overview

Chatot is built to assist in the moderation of servers and to integrate the resources available on Smogon into Discord. Some of these unique features include:

Moderation:
* Logging mod actions (kick/ban/timeouts) and user actions (boosting, post deletions, etc)
* Tickets
* Reaction Roles
* Inreased utility in banning/kicking/timing out users
* Mod posts
* Cross-server security

Resources:
* Lookup Pokemon info and sprites
* Quick access to Smogon's strategy dex
* Access to any resources available for Smogon metagames

Smogon Integrations:
* Forum monitoring and updates
* Linking your Discord and forum profiles
* Rate-My-Team notifications (main Smogon Discord only)

Fun!:
* Response to regular text (configurable)
* Games, like kunc and sheep

And more. The list of features is ever growing. All commands are described on this page, which is updated whenever new features are released.

## Command Usage

In the following list of commands, `<>` denote required fields while `[]` denote optional fields. At the least, the bot should be able to see previous messages and send them. The command definitions mention any additional permissions that may not be obvious; however, do not assume it is an exhaustive list.

Some commands are available in DMs or anywhere on Discord via a [user installation](./User%20Guide#Adding%20Chatot).These are defined in the `scope` fields below, using the following syntax:
* All guilds - command is available in any guild (server) that has added Chatot.
* Select guilds - command is available only in certain Chatot guilds.
* DMs with Chatot - command is usable in DMs with Chatot (subject to your DM perms).
* DMs with others - command is usable in DMs with 1+ users other than Chatot (requires User install).

Chatot relies on slash commands. If you aren't familiar with them, slash commands are integrated into your Discord clients and can be accessed at any time by using the '/' key. Once you select a command, Discord will prompt you for the required information and give you a list of optional fields. You can either click on them or hit tab/arrow keys to navigate through them (I haven't tried it on mobile, but I imagine it's pretty straightforward). Tab is your friend. It will take a little bit of time to get used to them if you aren't already, but I'm sure you'll find they offer many QoL improvements over the prefix system.

If you don't see a command listed when you type '/', you don't have permissions to use it. See the [Command permissions](./Management#command-permissions) section for instructions on changing permissions for each command.

If you mod a server, it is highly recommended you [enable developer mode](./User%20Guide#enabling-developer-mode).

**The usage of all commands requires the user to have Send Messages (Send Messages in Threads, where appropriate) permissions in the channel where they use the command. This is true for all types of commands -- slash, context (right click), and user.**

## Command List

Not all commands are available in every server. See the command details for specifics.

### Popular Commands

Everyone:
* `/dt`: Shows the details of a Pokemon/item/ability/etc
* `/tier`: Prints a format's resources from the SmogDex
* `/dex`: Links to an analysis within the SmogDex
* `/weakness`: Type effectiveness against a Pokemon/type combo
* `/sprite`: Lookup a Pokemon's sprite
* `/learn`: If and how a Pokemon learns a move
* `/verify`: Link your Smogon forum and Discord accounts
* `/directory`: Links to the Smogon Discord directory
* `/wiki`: Links to this wiki

Staff:
* `/config logging channel`: Sets up a channel to log server actions
* `/config verify reqs`: Configures verification requirements
* `/config verify button`: Adds a button users can press to verify
* `/config tickets`: Initializes a button for users to submit a help ticket to server staff
* `/modpost`: Creates a post any server staff can edit (see also: [edit](./Commands#edit))
* `/whois`: Looks up a user's forum-Discord connections

### All Commands

Server Management:
* [addemoji](./Commands#addemoji): Adds an image to the server as an emoji
* [config](./Commands#config): Various subcommands to manage server configurations (verify, tickets, etc)
* [custom](./Commands#custom): Manages prefix commands (i.e. !rule1) for the server
* [edit](./Commands#edit): Edits a modpost
* [emojistats](./Commands#emojistats): Dumps emoji usage in server
* [keepalive](./Commands#keepalive): Prevents a thread from archiving
* [modpost](./Commands#modpost): Creats a message any server staff can edit
* [perms](./Commands#perms): Explains a users permissions
* [rater](./Commands#rater): Manages the RMT rater database
* [reactrole](./Commands#reactrole): Setups a post users can react to to receive roles
* [rmt](./Commands#rmt): Manages the RMT channels and retrieves post counts
* [role](./Commands#role): Manages the userlist of a role
* [tourpings](./Commands#tourpings): Manages the Discord ping relay system
* [(un)sticky](./Commands#unsticky): Keeps a message pinned to the top


Moderation:
* [ban](./Commands#addemoji): Bans a user 
* [checkgban](./Commands#checkgban): Checks gban servers for ability to ban a user
* [find](./Commands#find): Locates a user's profile/ban/alts
* [gban](./Commands#gban): Bans a user from all official and opted-in servers
* [gkick](./Commands#gkick): Kicks a user from all official and opted-in servers
* [gunban](./Commands#gunban): ~~Bans guns from the chat~~ Unbans a user who was gbanned
* [kick](./Commands#kick): Kicks a user
* [modlog](./Commands#modlog): Lists punishments against a user
* [multiban](./Commands#multiban): Bans a user from multiple servers
* [multiunban](./Commands#multiunban): Unbans a user from multiple servers
* [opt](./Commands#opt): Manages gban subscription
* [syncgban](./Commands#syncgban): Ensures all gbans are enforced
* [timeout](./Commands#timeout): Times out a user
* [whois](./Commands#whois): Prints a user's forum/Discord connections


Info:
* [commands](./Commands#commands): Prints popular commands list
* [dex](./Commands#dex): Links to a SmogDex analysis
* [directory](./Commands#directory): Links to the Smogon Discord server directory
* [dt](/Commands#dt): Looks up info about a Pokemon/move/ability/item/etc
* [learn](./Commands#learn): If any how a Pokemon learns a move
* [randbats](./Commands#randbats): Displays the possible sets in PS's randbats
* [raters](./Commands#raters): Displays those who rate RMTs for a format
* [servers](./Commands#servers): Lists Chatot servers/server info
* [sprite](./Commands#sprite): Posts a Pokemon's sprite image
* [tier](./Commands#tier): Posts the SmogDex resources for a format
* [weakness](./Commands#weakness): Displays the type weaknesses for a Pokemon/type combo
* [wiki](./Commands#wiki): Links to this wiki


Utilities:
* [convert](./Commands#convert): Converts popular measurements between units
* [deletemydata](./Commands#deletemydata): Removes instances of your user id from the databases
* [fc](./Commands#fc): Manages your list of Friend Codes
* [games](./Commands#games): Starts a game with Chatot
* [livetour](./Commands#livetour): Creates a post users can react to to signup for a live tour
* [ping](./Commands#ping): See if the bot is responding
* [randrex](./Commands#randrex): Posts a picture of Rex, the dog.
* [reactors](./Commands#reactors): Lists who reacted to a message
* [remindme](./Commands#remindme): Creates a reminder message at the specified time
* [rmtpings](./Commands#rmtpings): Sets your subscription to the ping system for new RMTs based on your Discord status
* [timestamp](./Commands#timestamp): Posts a datetime as a Discord timestamp that renders in each person's timezone
* [verify](./Commands#verify): Links your Smogon forum and Discord accounts


Dev:
* [bulkdelete](./Commands#bulkdelete): Deletes multiple messages
* [channels](./Commands#channels): Fetches a channel
* [dumpunverified](./Commands#dumpunverified): Retrieves users who were manually verified
* [messagefetch](./Commands#messagefetch): Fetches a message
* [popgban](./Commands#popgban): Populates the database of gbans
* [reload](./Commands#reload): Reloads a command/event execution
* [syncdb](./Commands#syncdb): Ensures the database is up to date
* [testnotify](./Commands#testnotify): Tests the Discord notification system

