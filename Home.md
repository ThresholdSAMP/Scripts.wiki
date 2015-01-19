`#include <a_samp>`
`#include <zcmd>`
`#include <sscanf2>`

`#define DEATH_RESET     true`
`//DEATH_RESET indicates whether damages should be reset when a player dies. Can be set to 'true' or 'false'.`

`#define MAX_BODY_PARTS 7`
`#define MAX_WEAPONS 55`

`//	DIALOGS`
`#define D_DAMAGES 1`

`//	BODY PARTS`
`#define BODY_PART_TORSO 3`
`#define BODY_PART_GROIN 4`
`#define BODY_PART_RIGHT_ARM 5`
`#define BODY_PART_LEFT_ARM 6`
`#define BODY_PART_RIGHT_LEG 7`
`#define BODY_PART_LEFT_LEG 8`
`#define BODY_PART_HEAD 9`

`new Damage[MAX_PLAYERS][MAX_BODY_PARTS][MAX_WEAPONS];`

`//  CALLBACKS`
`public OnFilterScriptInit()`
`{`
	`print("\nDamage tracer successfully loaded.\n");`
	`return 1;`
`}`

`public OnFilterScriptExit()`
`{`
	`return 1;`
`}`

`public OnPlayerConnect(playerid)`
`{`
	`ResetDamages(playerid);`
	`return 1;`
`}`

`public OnPlayerDeath(playerid, killerid, reason)`
`{`
	`#if DEATH_RESET == true`
		`ResetDamages(playerid);`
	`#endif`
	`return 1;`
`}`

`public OnPlayerTakeDamage(playerid, issuerid, Float: amount, weaponid, bodypart)`
`{`
	`if(BODY_PART_TORSO <= bodypart <= BODY_PART_HEAD) Damage[playerid][(bodypart - 3)][weaponid]++;`
    `return 1;`
`}`

`//	COMMANDS`
`CMD:damages(playerid, params[])`
`{`
	`new id;`
	`if(sscanf(params, "u", id)) return SendClientMessage(playerid, 0xFFFF0000, "USAGE: {FFFFFF}/damages [playerid/PartOfName]");`
	`if(!IsPlayerConnected(id)) return SendClientMessage(playerid, -1, "This player is not connected.");`
	`DisplayDamages(playerid, id);`
	`return 1;`
`}`

`//	FUNCTIONS`
`ResetDamages(playerid)`
`{`
	`for(new i = 0; i < MAX_BODY_PARTS; i++)`
	`{`
		`for(new z = 0; z < MAX_WEAPONS; z++) Damage[playerid][i][z] = 0;`
	`}`
	`return 1;`
`}`

`CountDamages(playerid)`
`{`
	`new count = 0;`
	`for(new i = 0; i < MAX_WEAPONS; i++)`
	`{`
		`for(new z = 0; z < MAX_BODY_PARTS; z++) // We start at 3 because 3 is the first body part id and the last one is 9, 1,2 and 10 are invalid.`
		`{`
			`if(Damage[playerid][i][z]) count += Damage[playerid][i][z];`
		`}`
	`}`
	`return count;`
`}`

`GetBodyPartName(bodypart)`
`{`
	`new part[20];`
	`switch(bodypart)`
	`{`
		`case BODY_PART_TORSO:`
		`{`
			`Format:part("TORSO");`
		`}`
		`case BODY_PART_GROIN:`
		`{`
			`Format:part("GROIN");`
		`}`
		`case BODY_PART_LEFT_ARM:`
		`{`
			`Format:part("LEFT ARM");`
		`}`
		`case BODY_PART_RIGHT_ARM:`
		`{`
			`Format:part("RIGHT ARM");`
		`}`
		`case BODY_PART_LEFT_LEG:`
		`{`
			`Format:part("LEFT LEG");`
		`}`
		`case BODY_PART_RIGHT_LEG:`
		`{`
			`Format:part("RIGHT LEG");`
		`}`
		`case BODY_PART_HEAD:`
		`{`
			`Format:part("HEAD");`
		`}`
		`default:`
		`{`
			`Format:part("NONE");`
		`}`
	`}`
	`return part;`
`}`

`WeaponName(WeaponID)`
`{`
	`new name[20];`
	`GetWeaponName(WeaponID, name, 20);`
	`switch(WeaponID)`
	`{`
		`case 18:`
			`Format:name("Molotov Cocktail");`
		`case 44:`
			`Format:name("Thermal Goggles");`
		`case 45:`
			`Format:name("Night Vision Goggles");`
		`case 54:`
			`Format:name("Fall");`
		`case 0:`
			`Format:name("Fist");`
	`}`
	`return name;`
`}`

`DisplayDamages(toplayer, playerid)`
`{`
	`new title[50],`
		`damage[100],`
		`gText[1000],`
		`Name[MAX_PLAYER_NAME];`
	`GetPlayerName(playerid, Name[playerid], MAX_PLAYER_NAME);`
	`Format:title("%s's weapon damages", Name[playerid]);`
	`if(CountDamages(playerid) == 0) {`
		`return ShowPlayerDialog(toplayer, D_DAMAGES, DIALOG_STYLE_LIST, title, "There are no damages to display...", ">>>", "");`
	`}`
	`for(new i = 0; i < MAX_WEAPONS; i++)`
	`{`
		`for(new z = 3; z <= 9; z++)`
		`{`
			`if(Damage[playerid][i][Damages][z] > 0)`
			`{`
				`switch(i)`
				`{`
					`case 0..15:`
						`Format:damage("%d hits from %s to the %s\n", Damage[playerid][i][Damages][z], WeaponName(i), GetBodyPartName(z));`
					`case 54:`
						`Format:damage("%d falls to the %s\n", Damage[playerid][i][Damages][z], GetBodyPartName(z));`
					`default:`
						`Format:damage("%d bullets from %s to the %s\n", Damage[playerid][i][Damages][z], WeaponName(i), GetBodyPartName(z));`
				`}`
				`strins(gText, damage, 0);`
			`}`
		`}`
	`}`
	`ShowPlayerDialog(toplayer, D_DAMAGES, DIALOG_STYLE_LIST, title, gText, "Close", "");`
	`return 1;`
`}`