This page provides the permission nodes added by Blizzard.

**Commands:**

/ghelp: blizzard.command.ghelp

/velocity:callback: velocity.command.callback

_Note: The permission node for "/velocity:callback" is disabled by default, as denying access to the command can cause things to break. Do not enable the permission node or change who it is assigned to unless you know what you're doing!_

**Other:**

velocity.command.callback.output: See output messages when "/velocity:callback" is executed.

**Default:**

By default, regular players have access to the "/ghelp" command and the "/velocity:callback" command. The "/ghelp" command allows players to see what commands they have access to. The "/velocity:callback" command is used internally by plugins and the proxy itself.

The "velocity.command.callback.output" permission is not granted to anyone by default, as it is intended to be used for troubleshooting. If you need to see output for "/velocity:callback", simply enable the feature in the configuration file and grant yourself the "velocity.command.callback.output" permission node.