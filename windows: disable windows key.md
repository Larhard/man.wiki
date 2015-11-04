To disable the Windows key, follow these steps:

* Click Start, click Run, type regedt32, and then click OK.

* On the Windows menu, click HKEY\_LOCAL\_ MACHINE on Local Machine.

* Double-click the System\CurrentControlSet\Control folder, and then click the
Keyboard Layout folder.

* On the Edit menu, click Add Value, type in Scancode Map, click REG\_BINARY as
the Data Type, and then click OK.

* Type 00000000000000000300000000005BE000005CE000000000 in the Data field

	0000 0000 0000 0000 0300 0000 0000 5BE0 0000 5CE0 0000 0000

* Click OK.

* Close Registry Editor and restart the computer.
