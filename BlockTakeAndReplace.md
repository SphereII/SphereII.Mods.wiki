# BlockTakeAndReplace

TakeAndReplace allows you to pick up a block and have it automatically changed into another block, such as pulling boards off a window, leaving just the window.

&nbsp;

It allows you to filter not only what kind of block or shape you can pick up, but also which tool you need to use to do the picking up.

&nbsp;

&nbsp;

Main blocks.xml entry:

&nbsp;

\<property class="AdvancedPickUpAndPlace"\>

&nbsp; &nbsp; \<property name="Logging" value="false"/\>

&nbsp; &nbsp; \<property name="Legacy" value="true" /\>

&nbsp; &nbsp; \<property name="TakeWithTool" value="meleeToolRepairT1ClawHammer" /\>

\</property\>

&nbsp;

Legacy value allows you to pick up any block when you are holding the specified TakeWithTool. TakeWithTool is a comma delimited list.&nbsp;

&nbsp;

Notes:

\
\<property name="TakeWithTool" value="meeleeToolRepairT1ClawHammer" /\>

\- If this property is specified, the Take Prompt will only show when you are holding that item.

&nbsp; &nbsp; - This happens after we've checked ValidMaterial, and passed the material check for pick up.

&nbsp; &nbsp; - If this property is not specified, then the Take Prompt will show up for those blocks.

&nbsp; &nbsp; &nbsp; &nbsp; - Note: HoldingItem property is still valid. The item(s) specified in this property will half the time it takes for the block.&nbsp;

&nbsp;

\- If the item that you are holding has the tag "silenttake", then no sound will be played when a block is taken.

&nbsp; &nbsp; - This happens regardless if the tool is specified in TakeWithTool or HoldingItem.

\- If you can take a block, and have that tag on your hand item, no sound will be played.

&nbsp; &nbsp; - Updated the "Take Sound" to be more appropriate for the material you are taking.

&nbsp; &nbsp; &nbsp; &nbsp; - Wooden sound for wood materials. Steel sound for steel materials.

&nbsp;

&nbsp; &nbsp; - Added a property option CheckToolForMaterial, with the default being false.

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="CheckToolForMaterial" value="true"/

&nbsp;

&nbsp; &nbsp; - If this property is defined and set to true, then the block will check for a tag on the holding item

&nbsp; &nbsp; - The tag on the holding item must be the material ID that is allowed to be picked up.

&nbsp;&nbsp; &nbsp;

\<item name="meleeToolRepairT0StoneAxe"\>

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Allow the stone axe to pick up any block that is Mwood\_weak or Mwood\_regular.

\<property name="Tags" value="\<ommitted for clarity\>,Mwood\_weak, Mwood\_regular"/\>

&nbsp;

\<\!-- full example : --\>

\<append xpath="/shapes/shape\[@name='windowBoarded'\]"\>

&nbsp; &nbsp; \<property name="Class" value="TakeAndReplace, SCore"/\>

&nbsp; &nbsp; \<property name="CanPickup" value="true"/\>

&nbsp; &nbsp; \<property name="TakeDelay" value="8"/\>

&nbsp; &nbsp; \<property name="PickUpBlock" value="woodShapes:VariantHelper"/\>

&nbsp;

&nbsp; &nbsp; \<\!-- Only allow picking up window board blocks that are weak or regular wood --\>

&nbsp; &nbsp; \<property name="ValidMaterials" value="Mwood\_weak,Mwood\_regular"/\>

&nbsp;

&nbsp; &nbsp; \<\!-- Only allow picking up blocks with this tool being held. --\>

&nbsp; &nbsp; \<property name="TakeWithTool" value="meleeToolRepairT0StoneAxe,meleeToolRepairTazaStoneAxe"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Check the currently held tool's tag for the material of the block / shape being picked up --\>

&nbsp; &nbsp; \<\!-- note: That means that the stone axes must have a Mwood\_weak tags in order to pick up those blocks --\>

&nbsp; &nbsp; \<property name="CheckToolForMaterial" value="true" /\>

\</append\> &nbsp; &nbsp;

&nbsp;

&nbsp;

\- Created some helper shortcuts in order to reduce hard coding many references in the blocks.xml/shapes.xml

\- If the TakeWithTool property exists on the block / shape, then a lookup against the AdvancedPickUpAndPlace class is triggered.

&nbsp; &nbsp; -\> ValidMaterials operates the same style of lookup.

&nbsp;

\- This lookup uses the value of the TakeWithTool from the block/shape as a key to an entry in AdvancedPickUpAndPlace.

&nbsp;

For Example:

&nbsp;

&nbsp; &nbsp; \<\!-- Config Block --\>

&nbsp; &nbsp; \<property class="AdvancedPickUpAndPlace"\>

&nbsp; &nbsp; \<property name="Logging" value="false" /\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="meleeToolRepairT1ClawHammer" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<property name="WoodenFenceTools" &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; value="meleeToolRepairT0StoneAxe,meleeToolRepairT0TazasStoneAxe,meleeToolRepairT1ClawHammer,meleeToolAxeT1IronFireaxe,meleeToolAxeT2SteelAxe,meleeToolAxeT3Chainsaw"\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="woodMaterial" value="Mwood\_weak,Mwood\_regular"/\>

&nbsp; &nbsp; \</property\>

&nbsp;

And now, instead of defining a full tool list, or a full material list on the individual block, you can do something like this.

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="TakeWithTool" value="WoodenFenceTools" /\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="ValidMaterials" value="woodMaterial"/\>

&nbsp;

&nbsp;

\- You may append to the class with your own unique keys

&nbsp; &nbsp; \<append xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPickUpAndPlace'\]"\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="WoodenFenceTools" value="meleeToolRepairT0StoneAxe,meleeToolRepairT0TazasStoneAxe,meleeToolRepairT1ClawHammer,meleeToolAxeT1IronFireaxe,meleeToolAxeT2SteelAxe,meleeToolAxeT3Chainsaw" /\>

&nbsp; &nbsp; \</append\>

***
_Created with the Personal Edition of HelpNDoc: [Transform Your Documentation Process with HelpNDoc's Project Analyzer](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_
