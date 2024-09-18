# Configuration

The 0-SCore/Config/blocks.xml contains the Food spoilage snippet

&nbsp;

\<property class="FoodSpoilage"\>

&nbsp; &nbsp; \<property name="Logging" value="false"/\>

&nbsp;

&nbsp; &nbsp; \<\!-- Turns on Food spoilage--\>

&nbsp; &nbsp; \<property name="FoodSpoilage" value="false" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- This is necessary for v1.0 for a bug that has been fixed in v1.1 --\>

&nbsp; &nbsp; \<property name="UseAlternateItemValue" value="false" /\>

&nbsp;&nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Amount of spoilage per tick when an item is on the tool belt --\>

&nbsp; &nbsp; \<property name="Toolbelt" value="6" /\>

\
&nbsp; &nbsp; \<\!-- Amount of spoilage per tick when an item is in the back pack --\>

&nbsp; &nbsp; \<property name="Backpack" value="5" /\>

&nbsp;&nbsp; &nbsp;

\<\!-- Amount of spoilage per tick when in a standard container --\>

&nbsp; &nbsp; \<property name="Container" value="4" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- absolute minimum spoilage per tick --\> &nbsp; &nbsp;

&nbsp; &nbsp; \<property name="MinimumSpoilage" value="1" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- Global Setting Example value=10 &nbsp; 10 ticks per Spoilage increase. --\> &nbsp; &nbsp;

&nbsp; &nbsp; \<property name="TickPerLoss" value="10" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- When spoiled, this item will turn into this item.--\>

&nbsp; &nbsp; \<property name="SpoiledItem" value="foodRottingFlesh" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Determines if the entire stack spoils at the same time --\>

\<property name="FullStackSpoil" value="false" /\>

\</property\>

&nbsp;

&nbsp;

For items that are expected to spoil, you must set the following properties:

&nbsp;

\<property name="Spoilable" value="true" /\>

\<property name="ShowQuality" value="false"/\>

\<property name="SpoilageMax" value="1000" /\>

\<property name="SpoilagePerTick" value="1" /\>

&nbsp;

These items are optional, and will over-ride individual settings from the global setting in blocks

&nbsp;

\<property name="SpoiledItem" value="foodRottingFlesh" /\>&nbsp; &nbsp;

\<property name="TickPerLoss" value="500" /\> &nbsp; &nbsp; &nbsp;

&nbsp;

&nbsp;

For storage containers, you can configure them so that some containers will spoil faster, or slower, than the defaults.

&nbsp;

The higher the Preserve bonus, the slower it'll spoil.

&nbsp;

\<property name="PreserveBonus" value="1.75" /\>


***
_Created with the Personal Edition of HelpNDoc: [HelpNDoc's Project Analyzer: Incredible documentation assistant](<https://www.helpndoc.com/feature-tour/advanced-project-analyzer/>)_
