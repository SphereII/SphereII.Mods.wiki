# BlockTriggeredSDX

TriggerSDX block is a TileEntity that is always active, much like the DecoAoe Block, but allows for more configurable options.

&nbsp;

If you have a custom model, that includes an Animator object, you can allow it to animate when it's going stuff.

&nbsp;

You have the option to animate it based just on proximity, or force the user to actually look at the block before triggering.

&nbsp;

Regardless, when the animator is triggered, the following occur:

&nbsp;

"On" bool parameter is triggered in the animator

"TriggerOn" trigger parameter is triggered in the animator.

&nbsp;

If the RandomIndex property is set, then a random number between 0 and the value specified will be generated.

&nbsp;

This random value is stored in the "RandomIndex" integer parameter in the animator.

&nbsp;

&nbsp;

\<block name="myTestBlock"\>

\<property name="Class" value="TriggeredSDX, SCore"/\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; \<property name="AlwaysActive" value="true" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; \<\!-- How far out the tile entity will re-scan to detect the player --\>

&nbsp; &nbsp; &nbsp; \<property name="ActivationDistance" value="5" /\>

&nbsp;

&nbsp;&nbsp; &nbsp; &nbsp; \<\!-- this triggers a SetTrigger("On") when looked at --\>

\<property name="ActivateOnLook" value="true" /\>

&nbsp;

\<property name="RandomIndex" value="10" /\>

&nbsp;

\<\!-- allows the block to be used as a storage device --\>

&nbsp; &nbsp; &nbsp; \<property name="IsContainer" value="true" /\>

&nbsp;

&nbsp; &nbsp; &nbsp; \<\!-- Triggers the block if the buff buffCursed is active on the player, or if the player has a cvar called "cvar" with a value of 4, or if myOtherCvar is available, regardless of value --\>

&nbsp; &nbsp; &nbsp; \<property name="ActivationBuffs" value="buffCursed,cvar(4),myOtherCvar" /\>

&nbsp;

&nbsp; &nbsp; \<\!-- This will read the cvarName1, and mycvarName2 from the player, if it's on the player,

&nbsp; &nbsp; &nbsp; &nbsp; and sets Animator's matching value of the block. This only works if your block has an Animator.

&nbsp; &nbsp; --\>

&nbsp; &nbsp; &nbsp; \<property name="CopyCVarToAnimator" value="cvarName1;mycvarName2" /\>

\</block\>

***
_Created with the Personal Edition of HelpNDoc: [Make your documentation accessible on any device with HelpNDoc](<https://www.helpndoc.com/feature-tour/produce-html-websites/>)_
