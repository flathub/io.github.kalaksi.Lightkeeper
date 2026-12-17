# LightkeeperRM

**LightkeeperRM (Remote Management) is a customizable server management tool for maintaining servers over SSH.**
Lightkeeper provides efficient view over server's resources and reduces repetitive typing.
It simplifies general maintenance tasks such as upgrades, monitoring, debugging and configuration.

**Agentless monitoring of hosts and certificates.**
No additional daemons, agents or other software is needed on target hosts. LightkeeperRM will only run standard Linux commands already available on
the host.
You can see executed commands through debug log and on target hosts's logs (depending on setup), so it's easy to audit and debug.

**Extensive keyboard shortcuts**.
Lightkeeper uses hotkeys extensively and gets out of the way in case you need to use terminal.
Just press Ctrl-T to open a terminal in a new tab.

**LightkeeperRM is customizable**, modular and easily extendable, so that it can be modified for different needs.

# MCP
`lightkeeper-mcp` lets AI assistants monitor or manage hosts through `lightkeeper-core` over a restricted `mcp.sock`.  
Host access can be limited to read-only operations or to specific modules per-host. See the MCP settings tab in Lightkeeper's preferences dialog.

MCP currently requires a running standalone `lightkeeper-core`, either on the same machine as the MCP client
or on another host. The backend embedded in the desktop app does not expose `mcp.sock` yet.
See https://github.com/kalaksi/lightkeeper/blob/master/doc/lightkeeper-mcp.md for setup.
