# MinEventActionChangeFactionSDX

A triggered effect that allows changing of an entity's faction.

&nbsp;

\<\!-- Change the faction to Bandits --\>

\<triggered\_effect trigger="onSelfBuffStart" action="ChangeFactionSDX, SCore" target="self" value="bandits" /\>

&nbsp;

\<\!-- Change the faction to the undead --\>

\<triggered\_effect trigger="onSelfBuffStart" action="ChangeFactionSDX, SCore" target="self" value="undead" /\>

&nbsp;

\<\!-- Change the faction back to the original value it had --\>

\<triggered\_effect trigger="onSelfBuffStart" action="ChangeFactionSDX, SCore" target="self" value="original" /\>

***
_Created with the Personal Edition of HelpNDoc: [Make Help Documentation a Breeze with a Help Authoring Tool](<https://www.helpauthoringsoftware.com/articles/what-is-a-help-authoring-tool/>)_
