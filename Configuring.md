# Configuring

The ConfigurationBlock contains settings that enable and customize the properties.

&nbsp;

\<property class="AdvancedPlayerFeatures" \>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Enables item weight encumbrance on the Player bag --\>

&nbsp; &nbsp; \<property name="Encumbrance" value="false" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- how much encumbrance before "max" threshold is set, and penalties are incurred. --\>

&nbsp; &nbsp; \<\!-- MaxEncumbrance value can be over-ridden by having a cvar of the same name on the player --\>

&nbsp; &nbsp; \<\!-- The CVar value will over-ride his value. --\>

&nbsp; &nbsp; \<property name="MaxEncumbrance" value="10000" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- This cvar value will be placed on the player and will be a percentage of encumbrance. --\>

&nbsp; &nbsp; \<\!-- 1f = at max encumbrance. 1.5, 50% over encumbrance --\>

&nbsp; &nbsp; \<property name="EncumbranceCVar" value="encumbranceCVar" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Include Tool belt? --\>

&nbsp; &nbsp; \<property name="Encumbrance\_ToolBelt" value="false" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Include equipment ? --\>

&nbsp; &nbsp; \<property name="Encumbrance\_Equipment" value="false" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- Each item that does not have a ItemWeight property will be weighed at this value. --\>

&nbsp; &nbsp; \<property name="MinimumWeight" value="0.1" /\>

\</property\> &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp;

The MimumWeight property sets a minimum weight for all items in the game.&nbsp;

&nbsp;

This property can be over-ridden on any items.xml or a blocks.xml using the ItemWeight property.

&nbsp;

\<property name="ItemWeight" value="10" /\>

&nbsp;

&nbsp;

You can use the following xml pattern to modfy these features:

&nbsp;

\<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='Encumbrance'\]/@value"\>true\</set\>

\<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='Encumbrance\_ToolBelt'\]/@value"\>true\</set\>

\<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='Encumbrance\_Equipment'\]/@value"\>true\</set\>

\<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='MinimumWeight'\]/@value"\>1\</set\>


***
_Created with the Personal Edition of HelpNDoc: [Easy CHM and documentation editor](<https://www.helpndoc.com>)_
