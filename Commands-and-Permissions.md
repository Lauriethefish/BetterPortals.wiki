# Commands
BetterPortals has a small number of commands, used for creating and removing portals, as well as admin.

- `/bp help` - displays a page with a list of all commands
- `/bp reload` - reloads the plugin, applying any changes in the config file
- `/bp remove [remove destination]` - Removes the nearest portal to the player. Setting remove destination to true will also remove any portals coming back to the portal removed
- `/bp setname <newName>` - Sets the name of a custom portal. The name must be one word!

For use of `/bp wand`, `/bp origin`, `/bp destination and /bp link`, see [[Creating Custom Portals]]
For use of `/bp linkexternal`, see [[Creating Cross Server Portals]]

# Permissions
- `betterportals.reload` - Allows you to use /bp reload
- `betterportals.wand` - Allows you to get and use the wand with /bp wand
- `betterportals.select` - Gives you access to /bp origin/destination
- `betterportals.link` - Gives you access to /bp link
- `betterportals.linkexternal` - Gives you access to /bp linkexternal
- `betterportals.remove` - Gives you access to /bp remove to remove custom portals that you created.
- `betterportals.remove.others` - Allows you to remove nether portals and custom portals you didn't create.
- `betterportals.setname` - Allows you to set the name of custom portals.
- `betterportals.setname.others` - Allows you to set the name of custom portals that you didn't create.
- `betterportals.see` - Allows people to see through portals (default everyone).
- `betterportals.use` - Allows people to teleport through portals (default everyone)

# Portal Specific Permissions
It is possible to configure specific permissions for nether portals in particular worlds, or particular custom portals.
Portal specific permissions are given to all players by default, but you can manually negate them to disallow certain players from using or viewing through a portal.
To use *any* portals, players must have `betterportals.use`.
To see through *any* portals, players must have `betterportals.see`.

**Permissions are as below:**
- `betterportals.use.nether.originWorldName` - Allows you to teleport through nether portals that go from `originWorldName` to somewhere else. (default to everyone for each world)
- `betterportals.see.nether.originWorldName` - Allows you to look through nether portals that go from `originWorldName` to somewhere else. (default to everyone for each world).
- `betterportals.use.custom.portalName` - Allows you to teleport through custom portals with the name `portalName`. (default to everyone for all portals)
- `betterportals.see.custom.portalName` - Allows you to see through custom portals with the name `portalName`. (default to everyone for all portals).

An example of setting these with luckperms could be like below:
`/lp user Lauriethefish permission set betterportals.see.custom.myPortal false`