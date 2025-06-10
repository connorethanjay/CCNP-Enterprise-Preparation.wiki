## Command Modes in IOS and IOS XE

* User EXEC mode

`Router>`

* Privileged EXEC mode

`Router#`

* Global configuration mode

`Router(config)#`

* Specific configuration modes

`Router(config-if)#`

* Configuration submodes (eg. Subinterface configuration)

`Router(config-subif)#`

## Context-sensitive help commands

<img src=https://github.com/user-attachments/assets/a6727455-8714-47f0-b224-8f9ffdc70cf2 width=65%>

* To view all available commands in a mode via the context sensitive help commands, enter the ? command

## Tips and Tricks

* To run an exec-level command in the config-level mode, use the "do" command.

`Router(config)# do show ip interface brief`
