# Encumbrance

The 0-SCore Encumbrance allows a modder to add a simple weight management system.

&nbsp;

The Encumbrance feature itself only performs the calculations to set the cvar number. It is up to the modder themselves on how to use that cvar to apply it to their players

&nbsp;

For example, having the cvar value being used to calculate the player speed or movement.

&nbsp;

Release Notes:

&nbsp;

\- Encumbrance check fires when something is added / removed from back pack, toolbelt, and equipment.

&nbsp;

\- Once encumbrance is calculated, it's total value is added to a cvar, specified in the Config block.&nbsp;

By default, this is encumbranceCVar.

&nbsp;

\- The value of the cvar is based on percent.&nbsp; When set to 1f, the player is considered at MaxEncumbrance.&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - A value of 1.5 means the player is considered to b e 50% over encumbered.

&nbsp;

\- Maximum Encumbrance is read from the Config Block. However, if the CVar "MaxEncumbrance" is set, it will use that value instead.

&nbsp;

\- If Max Encumrabrance drops below 0, it will be reset to the default Config Block Entry.

&nbsp;

\- The CVar will not be reset, only the value being used to perform the calculation.

&nbsp;

\- ItemWeight can be 0, and can also be negative numbers.

***
_Created with the Personal Edition of HelpNDoc: [Keep Your Sensitive PDFs Safe with These Easy Security Measures](<https://www.helpndoc.com/step-by-step-guides/how-to-generate-an-encrypted-password-protected-pdf-document/>)_
