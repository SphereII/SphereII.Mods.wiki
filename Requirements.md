# Requirements

The 0-SCore provides some new Buff Requirements.&nbsp;

&nbsp;

### \- FactionRelationshipValue, SCore

&nbsp;

Example: The faction relationship must be "like" or higher.

\<requirement name="FactionRelationshipValue, SCore" operation="GTE" value="like" /\>

&nbsp;

\<\!-- You can also use the numeric value for "like": --\>

\<requirement name="FactionRelationshipValue, SCore" operation="GTE" value="600" /\>

&nbsp;

Example: You have set a custom cvar named "charisma", with a value of 0 - 1000, and the faction

relationship must be lower than that value.

\<requirement name="FactionRelationshipValue, SCore" operation="LT" value="@charisma" /\>

&nbsp;

### &nbsp;
### \- HoldingItemDurability, SCore
### &nbsp;&nbsp; &nbsp;

\<\!-- Happens when the item is 100% broken --\>

\<requirement name="HoldingItemDurability, SCore" operation="Equals" value="1"/\>

&nbsp;

\<\!-- Happens when the item is 50% broken --\>

\<requirement name="HoldingItemDurability, SCore" operation="Equals" value="0.5"/\>

&nbsp;

### &nbsp;
### \- RequirementEveryDawn, SCore

\<\!-- Every dawn at 7 --\>

\<requirement name="RequirementEveryDawn, SCore" value="7"/\>

&nbsp;

### &nbsp;
### \- RequirementEveryXDaySDX, SCore

\<\!-- Every 7 days --\>

\<requirement name="RequirementEveryXDaySDX, SCore" value="7"/\>

&nbsp;

\<\!- Blood Moon --\>

\<requirement name="RequirementEveryXDaySDX, SCore" value="0"/\>

### &nbsp;
### \- RequirementEveryXHourSDX, SCore

\<\!-- Every 7th hour --\>

\<requirement name="RequirementEveryXHourSDX, SCore" value="7"/\>

### &nbsp;
### \- RequirementIsBloodMoonDMT, SCore

\<\!-- true if not a blood moon --\>

\<requirement name="RequirementIsBloodMoonDMT, SCore" invert="true" /\>

&nbsp;

\<\!-- true if a blood moon --\>

\<requirement name="RequirementIsBloodMoonDMT, SCore" /\>

### &nbsp;
### \- RequirementIsNearFire, SCore

\<\!-- is within 5 blocks of a fire. Uses fire mod --\>

\<requirement name="RequirementIsNearFire, SCore" range="5" /\>

### &nbsp;
### \- RequirementIsOutdoor, SCore

\<\!-- Is the player outside, with an open sky above ?--\>

\<requirement name="RequirementIsOutdoor, SCore" /\>

### &nbsp;
### \- RequirementIsUnderGround, SCore

\<\!-- Is the player underneath the terrain --\>

\<requirement name="RequirementIsUnderGround, SCore" /\>

### &nbsp;
### \- RequirementLookingAt, SCore

\<\!-- Is the player looking at the specified tile entity? --\>

\<requirement name="RequirementLookingAt, SCore" block="campfire" /\>

&nbsp;

\<\!-- Is the player looking at one of the specified tile entities? --\>

\<requirement name="RequirementLookingAt, SCore" block="campfire, workstation" /\>

&nbsp;

\<\!-- is the player looking at any tile entity? --\>

\<requirement name="RequirementLookingAt, SCore" block="Any" /\>

&nbsp;

\<\!-- This cvar will be placed on the player, but it's really just an offset.&nbsp;

&nbsp; &nbsp; if the block is lower than your feet, this value will be -1.

&nbsp; &nbsp; If the block is the same y position, this value will be 0.

&nbsp; &nbsp; if the block is at eye height, then this value will be 1.

&nbsp; &nbsp; if the block is higher than eye height, this value will be 2.

&nbsp; &nbsp; Note: I don't remember what this was for.

\--\>

\<requirement name="RequirementLookingAt, SCore" block="campfire, workstation" cvar="cvarFocusedBlock" /\>

### &nbsp;
### \- RequirementOnSpecificBiomeSDX, SCore

\<\!-- True if the player is in the specific biome.

\<requirement name="RequirementOnSpecificBiomeSDX, SCore" biome="pine\_forest" /\>

### &nbsp;
### \- RequirementSameFactionSDX, SCore

\<\!-- true if the player (or the entity it's running on ) is the same as this faction. --\>

\<requirement name="RequirementSameFactionSDX, SCore" faction="animalsCows" /\>

&nbsp;

\<\!-- If targeting another entity (such as one the player has just killed), add target="other" --\>

\<requirement name="RequirementSameFactionSDX, SCore" faction="animalsCows" target="other" /\>

***
_Created with the Personal Edition of HelpNDoc: [Maximize Your Documentation Capabilities with HelpNDoc's User-Friendly UI](<https://www.helpndoc.com/feature-tour/stunning-user-interface/>)_
