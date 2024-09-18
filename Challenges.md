# Challenges

Challenges were introduced into the game in the first V1 release. The 0-SCore has expanded the available challenges

&nbsp;

Notes:

&nbsp;

Challenges are defined in the challenges.xml file. There's 3 parts to a challenge:

&nbsp;

&nbsp;

&nbsp; &nbsp; \<\!-- Creates a new category at the top of the Challenges window --\>

\<challenge\_category name="AbilityCategory" title="Ability Challenges" icon="ui\_game\_symbol\_challenge\_category2" /\>

&nbsp;

\<\!-- Creates a new Group, which is a row in a new category. 10 Challenges can be added to a group --\>

\<challenge\_group category="AbilityCategory" name="PerceptionGroup" title\_key="perceptionChallenges\_key" reward\_text\_key="No Rewards" reward\_event="NoEvent"&nbsp; /\>

&nbsp;

&nbsp; &nbsp; \<\!-- an individual challenge that is added to the row --\>

&nbsp;&nbsp; &nbsp; &nbsp; \<challenge name="rifle01"&nbsp;

title\_key="gunRifleT0PipeRifle"&nbsp;

icon="ui\_game\_symbol\_long\_shot"&nbsp;

group="PerceptionGroup"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; short\_description\_key="challengeKillZombies"&nbsp;

description\_key="challengeKillZombiesDesc"&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; reward\_text\_key="challenge\_reward\_1000xp"&nbsp;

reward\_event="challenge\_reward\_1000"\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<objective type="KillWithItem, SCore" count="10" item="gunRifleT0PipeRifle"&nbsp; /\>

&nbsp; &nbsp; &nbsp; &nbsp; \</challenge\>

&nbsp;

Examples can be found here: [https://github.com/SphereII/SphereII.Mods/tree/master/Mods/SphereII%20Challenges/Config](<https://github.com/SphereII/SphereII.Mods/tree/master/Mods/SphereII%20Challenges/Config>)

***
_Created with the Personal Edition of HelpNDoc: [Effortlessly bring your documentation online with HelpNDoc](<https://www.helpndoc.com/feature-tour/produce-html-websites/>)_
