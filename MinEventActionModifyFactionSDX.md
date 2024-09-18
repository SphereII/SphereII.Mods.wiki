# MinEventActionModifyFactionSDX

This modifies the relationship with the faction specified, and adjusts it accordingly.

&nbsp;

&nbsp;

\<\!-- Gives 10 points to the relationship with bandits --\>

\<triggered\_effect trigger="onSelfBuffStart" action="ModifyFactionSDX, SCore" target="self" faction="bandits" value="10" /\>&nbsp;

&nbsp;

\<\!-- Takes 10 points away to the relationship with the undead. --\>

\<triggered\_effect trigger="onSelfPrimaryActionEnd" action="ModifyFactionSDX, SCore" target="self" faction="undead" value="-10" /\> //Take away 10 points to the relationship with undead


***
_Created with the Personal Edition of HelpNDoc: [Effortlessly Create Encrypted, Password-Protected PDFs](<https://www.helpndoc.com/step-by-step-guides/how-to-generate-an-encrypted-password-protected-pdf-document/>)_
