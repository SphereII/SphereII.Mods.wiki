# MinEventActionAddByFactionSDX

This will add the specified buff to others within the AoE range, that matches the faction.

&nbsp;

ie, if you are running it on an animal, the AoE won't apply to the zombies.

&nbsp;

\<triggered\_effect trigger="onSelfBuffUpdate" action="AddBuffByFactionSDX, SCore" target="selfAOE" range="4" buff="buffAnimalFertility"&nbsp; /\>

\<triggered\_effect trigger="onSelfBuffUpdate" action="AddBuffByFactionSDX, SCore" target="selfAOE" range="4" mustmatch="true" buff="buffAnimalFertility"&nbsp; /\>

***
_Created with the Personal Edition of HelpNDoc: [Experience the Power and Ease of Use of a Help Authoring Tool](<https://www.helpndoc.com>)_
