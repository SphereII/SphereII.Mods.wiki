# Core Features

&#48;-SCore contains many scripts and harmony patches to complete its objections.

&nbsp;

Many such features are turned off by default, as the purpose of the 0-SCore is a general purpose mod that allows modders to customize it.

&nbsp;

Most features are configured via the 0-SCore/Config/blocks.xml

&nbsp;

Here is a small snippet:&nbsp;

&nbsp;

\<block name="ConfigFeatureBlock"\>

&nbsp; &nbsp; \<property name="Extends" value="terrDesertGround"/\>

&nbsp; &nbsp; \<\!-- snip --\>

&nbsp; &nbsp; \<property class="AdvancedPlayerFeatures" \>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="Logging" value="true"/\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Player cannot jump and place a block under neath them--\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="AntiNerdPole" value="false" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Allow you to fit through one block spaces --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="OneBlockCrouch" value="false" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Damages the player if they hit something with their bare hands. --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="SoftHands" value="false" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Disables the player from picking up a vehicle and putting it in their pocket. --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<property name="VehicleNoTake" value="false" /\>

&nbsp; &nbsp; \</property\>

&nbsp; &nbsp; \<\!-- snip --\>

\</block\>

&nbsp;

In the above snippet, there's some features specifically for the player. Turning the feature from false to true will enable it.&nbsp;

&nbsp;

Other features are more complex, and will take more time to sort out, such as Food Spoilage and Crafting From Containers.

&nbsp;

The 0-SCore's Config/blocks.xml is not meant to be editted by the player or modder directly. Doing so will make it more difficult to update the 0-SCore version, as your changes will

be over-written. Simply re-using a modify blocks.xml could cause other problems, as new features are added.

&nbsp;

Instead, use another modlet to modify the blocks. It's important that this modlet loads after 0-SCore.

&nbsp;

\<configs\>

&nbsp; &nbsp; \<set xpath="/blocks/block\[@name='ConfigFeatureBlock'\]/property\[@class='AdvancedPlayerFeatures'\]/property\[@name='OneBlockCrouch'\]/@value"\>true\</set\>

\</configs\>

&nbsp;


***
_Created with the Personal Edition of HelpNDoc: [Single source CHM, PDF, DOC and HTML Help creation](<https://www.helpndoc.com/help-authoring-tool>)_
