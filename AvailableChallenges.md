# Available Challenges

### \-KillWithItem, SCore

To pass this challenge, you must killed zombies with the specified item. This extends the KillByTag objective, and thus supports

all those attributes as well. Multiple item="" can be listed as a comma-delimited list.

&nbsp;

\<\!-- Kill two zombies in a row with a gunHandgunT1Pistol --\>

\<objective type="KillWithItem, SCore" count="2" item="gunHandgunT1Pistol" /\>

\
&nbsp; &nbsp; Rather than item name itself, you could also use item\_tag

&nbsp;

\<objective type="KillWithItem, SCore" count="2" item\_tags="handgunSkill"&nbsp; /\>

&nbsp;

ItemName is checked first, then item tags. If either passes, then vanilla code is checked for the other tags and checks.

You may also add the option entity tags and target\_name\_key for localization.

&nbsp;

By default, the entity\_tags and target\_name\_key is zombie and xuiZombies, respectively. These can be over-ridden via xml.

&nbsp;

\<objective type="KillWithItem, SCore" count="2" item="gunHandgunT1Pistol" entity\_tags="zombie" target\_name\_key="xuiZombies" /\>

&nbsp;

Other attributes available are:

&nbsp; &nbsp; target\_name="zombieMarlene"

&nbsp; &nbsp; biome="snow"

&nbsp; &nbsp; killer\_has\_bufftag="buff\_tags"

&nbsp; &nbsp; killed\_has\_bufftag="buff\_tags"

&nbsp; &nbsp; is\_twitch\_spawn="true/false"

&nbsp;

Note About Traps:&nbsp;

&nbsp;

If the item is a trap, such as a landmine, then the owner ID is not set on it. There is no way to track down, or give exp to a player

for the kill. I did add a check for this, so that you can use a landmine for a challenge.&nbsp;

&nbsp;

If a zombie dies from a trap, and the player is within 50 blocks, it will count towards the challenge.

&nbsp;

### \- Decapitation

&nbsp; &nbsp; - New challenge to keep track of decapitations. Supports xml attributes from KillWithItem

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="Decapitation, SCore" count="10" item\_tag="gun"&nbsp; /\>

\<objective type="Decapitation, SCore" count="10" item\_tag="knife,machete"&nbsp; /\>

&nbsp;

### \- Craft With Ingredient

&nbsp; &nbsp; - New challenge objective to allow a player to craft with a certain ingredient, rather than a recipe itself.

&nbsp;

&nbsp; &nbsp; \<objective type="CraftWithIngredient, SCore" count="2" ingredient="resourceLegendaryParts"/\>

&nbsp;

### \- Burn Down a Building

&nbsp; &nbsp; - New challenge to reward a player for burning down a house using the fire mod.

&nbsp;

\<objective type="BlockDestroyedByFire, SCore" count="20" /\>

&nbsp;

### \- Start a Fire

&nbsp; &nbsp; - New challenge to reward a player for starting a fire.

\<objective type="StartFire, SCore" count="20" /\>

&nbsp;

### \- Out of Control Fire

&nbsp; &nbsp; - New challenge to reward a player for having a large fire

\<objective type="BigFire, SCore" count="20" /\>

&nbsp;

### \- Extinguish Fire

&nbsp; &nbsp; - New challenge to reward a player for extinguishing some blocks.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="ExtinguishFire, SCore" count="20" /\>

&nbsp;

&nbsp; &nbsp; - World's more boring challenge for a pyro

&nbsp;

### \- BlockDestroyed

\- Break a block or a material on a block, and further define if it's in a certain biome and/or poi / poi\_tag.

&nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" block="cntRetroFridgeVer1Closed" /\>

&nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" block="cntRetroFridgeVer1Closed" biome="burn\_forest"&nbsp; /\>

&nbsp; &nbsp; \<objective type="BlockDestroyed, SCore" count="20" block="cntRetroFridgeVer1Closed" biome="burn\_forest" poi="traderJen" /\>

\<objective type="BlockDestroyed, SCore" count="20" material="Mmetal" biome="pine\_forest" poi\_tags="wilderness" /\>

### &nbsp;
### \- CompleteQuestStealth, SCore

A new challenge objective to monitor your stealth kills during a quest.

To pass this challenge, you must do consecutive stealth kills until you've reached the desired count.

If the stealth kill chain is broken, the Challenge is reset.

&nbsp;

If the intention is that the full quest be done 100% stealth, set the count to be higher than the expected number of zombies

Once the Sleeper volumes are all cleared for the QuestObjectiveClear, then the challenge will complete, regardless if

the Count is equaled to the count specified.

&nbsp;

\<\!-- Kill two entities in a row with a stealth kill, during a quest. --\>

\<objective type="CompleteQuestStealth, SCore" count="2"/\>

&nbsp;

\<\!-- Kill all entities in a row with a stealth kill, during a quest. --\>

\<objective type="CompleteQuestStealth, SCore" count="1000"/\>

### &nbsp;
### &nbsp;
### \- StealthStreak Challenge&nbsp;

A new challenge objective to monitor your stealth kills

To pass this challenge, you must do consecutive stealth kills until you've reached the desired count.

&nbsp;

If a kill is registered, and is not a sneak kill, then the challenge resets.

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

\<\!-- Kill two entities in a row with a stealth kill --\>

\<objective type="StealthStreak, SCore" count="2"/\>

&nbsp;

This challenge extends from KillWithItem, and supports all those tags as well.


***
_Created with the Personal Edition of HelpNDoc: [Powerful and User-Friendly Help Authoring Tool for Markdown Documents](<https://www.helpndoc.com/feature-tour/markdown-import-export-using-helpndoc-help-authoring-tool/>)_
