# Configuring

This feature will only be enabled if the Locks modlet is available, and it's turned on.&nbsp; Locks itself will control the turning it on, so you will not have to do this.

&nbsp;

The difficulty is scaled at 4 different rates, depending on the HP of the storage container.

&nbsp;

&nbsp;

\<property class="AdvancedLockpicking" \>

&nbsp; &nbsp; \<\!-- This feature is only available when this modlet is loaded. --\>

&nbsp; &nbsp; \<property name="RequiredModlet" value="Locks" /\>

&nbsp;

&nbsp; &nbsp; \<property name="Logging" value="false"/\>

&nbsp; &nbsp; \<property name="AdvancedLocks" value="false" /\>

&nbsp; &nbsp; \<property name="QuestFullReset" value="true" /\>

\<property name="LockPrefab" value="#@modfolder(Locks):Resources/Locks.unity3d?Lockset01" /\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; \<\!-- 4 types of locks based on difficult. Easier to most difficult. --\>

&nbsp; &nbsp; \<property name="MaxGiveAmount" value="10,8,6,4" /\>

&nbsp; &nbsp; \<property name="BreakTime" value="1.2,1.0,.8,.6" /\>

&nbsp; &nbsp; \<property name="Left" value="Keypad4" /\>

&nbsp; &nbsp; \<property name="Right" value="Keypad6" /\>

&nbsp; &nbsp; \<property name="Turn" value="Keypad8,Keypad5,Keypad2" /\>

\</property\>

***
_Created with the Personal Edition of HelpNDoc: [Converting Word Documents to eBooks: A Step-by-Step Guide with HelpNDoc](<https://www.helpndoc.com/step-by-step-guides/how-to-convert-a-word-docx-file-to-an-epub-or-kindle-ebook/>)_
