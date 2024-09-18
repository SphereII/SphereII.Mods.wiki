# MinEventActionModifyRelatedFactionsSDX

Changes the target's relationship with the specified faction, and all the specified related factions (if any), according to the relationships between the faction and the related factions.

&nbsp;

See full documentation:&nbsp; [https://github.com/SphereII/SphereII.Mods/blob/master/Mods/0-SCore/Scripts/MinEvents/MinEventActionModifyRelatedFactionsSDX.cs](<https://github.com/SphereII/SphereII.Mods/blob/master/Mods/0-SCore/Scripts/MinEvents/MinEventActionModifyRelatedFactionsSDX.cs>)

&nbsp;

&nbsp;

\<\!-- Adds 10 points to the player's relationship with the red team. --\>

\<triggered\_effect trigger="onSelfPrimaryActionEnd" action="ModifyRelatedFactionsSDX, SCore" target="self" faction="redteam" value="10" /\>

&nbsp;

\<\!-- Subtracts 10 points to the player's relationship with white river, and adjusts the player's relationships with&nbsp;

bandits, red team, blue team, and green team

&nbsp;\<triggered\_effect trigger="onSelfPrimaryActionEnd" action="ModifyRelatedFactionsSDX, SCore" target="self" faction="whiteriver" value="-10" related="bandits,redteam,blueteam,greenteam" /\>

***
_Created with the Personal Edition of HelpNDoc: [Keep Your Sensitive PDFs Safe with These Easy Security Measures](<https://www.helpndoc.com/step-by-step-guides/how-to-generate-an-encrypted-password-protected-pdf-document/>)_
