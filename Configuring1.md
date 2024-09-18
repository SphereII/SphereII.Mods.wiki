# Configuring

Crafting From Containers has a few features to turn it on and off.

&nbsp;

The features are spread over two different Class configurations: Advanced Recipes and BlockUpgradeRepair.

&nbsp;

&nbsp;

\<property class="AdvancedRecipes" \>

\<\!-- Enable Remote Crafting Feature Experimental --\>

\<property name="ReadFromContainers" value="false"/\>

&nbsp;

\<\!-- reasonable block range seems to be around 10. --\>

\<property name="Distance" value="10" /\>

\
\<\!-- shows name of opened container/workstation in log --\>\
\<property name="Debug" value="false" /\>

\
\<\!-- disable remote crafing on named workstations case sensitive--\>

\<property name="BroadcastManage" value="false"/\>

&nbsp;

\<\!-- disable remote crafing from named containers. case sensitive e.g storageCrate, birdNest --\>

\<property name="disablereceiver" value="forge, tbd" /\>

&nbsp;

\<\!-- enables sending only from workstations in disablesender--\>

\<property name="disablesender" value="" /\>

\<property name="Invertdisable" value="false"/\>

&nbsp;

\<\!-- disable remote crafing on workstation from certain containers. e.g workbench:storageCrate, birdNest;campfire:birdNest,storageCrate --\>

\<\!-- sections are separated by ";" workstation and containers by ":" containers are separated by ",". workstations can be grouped by "," e.g workbench,campfire:birdNest,storageCrate --\>

\<property name="nottoWorkstation" value=""/\>

&nbsp;

\<\!-- enables remote crafing on workstations only from named containers. e.g workbench:storageCrate, birdNest;campfire:birdNest,storageCrate --\>

\<\!-- binds are separated by ";" workstation and containers by ":" containers are separated by ",". workstations can be grouped by "," e.g workbench,campfire:birdNest,storageCrate --\>

\<property name="bindtoWorkstation" value=""/\>

\<property name="enforcebindtoWorkstation" value="false"/\>

\<\!-- disables remote crafting if not bound --\>\
\</property\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

\<property class="BlockUpgradeRepair" \>

\<\!-- disables repair/upgrade when enemies nearby --\>

\<property name="BlockOnNearbyEnemies" value="false"/\>

\<property name="DistanceEnemy" value="30" /\>

\<\!-- remote repair/upgrade --\>

\<property name="ReadFromContainers" value="false"/\>

\<property name="Distance" value="40" /\>

\</property\>

***
_Created with the Personal Edition of HelpNDoc: [Achieve Professional Documentation Results with a Help Authoring Tool](<https://www.helpndoc.com/news-and-articles/2022-09-27-why-use-a-help-authoring-tool-instead-of-microsoft-word-to-produce-high-quality-documentation/>)_
