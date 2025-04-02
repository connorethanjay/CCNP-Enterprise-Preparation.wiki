# Recovering a password using ROMMON mode

When accessing a switch using a console session, either hold the MODE button or press CTRL+C to send a break command.

* <img src=https://github.com/user-attachments/assets/3ec66c65-9bc7-4bd0-b2b1-1865958e251c width=55%>

Issue the flash_init command to initialize the flash filesystem.

* <img src=https://github.com/user-attachments/assets/bc40956c-3ef5-4329-9bac-0663bc4ae0c0 width=55%>

Rename the config file (config.text) to config.old and then boot the switch. This will boot the switch without a startup config. Then boot the switch using the "boot" command.

* <img src=https://github.com/user-attachments/assets/8cbf8568-ef48-48a4-b03a-03be15c329c4 width=50%>

Once your switch is booted and you have aborted the initial configuration dialog. Enter privileged exec mode and rename the config.old file to config.text.

*