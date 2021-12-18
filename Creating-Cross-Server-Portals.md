This guide will show you how to set up the plugin to create cross-server portals

# Security Notice (Please Read)
Due to a security hole in BP's encryption code, you should **NEVER** expose the BetterPortals port to the wider internet, as this can easily lead to a man-in-the-middle attack.

**Make sure that the BP port (default `25510`) is only accessible on the same machine.**

This should be done by setting `bindAddress` to `127.0.0.1` as outlined in step 5, but you can also use UFW or another firewall to disallow the port.

# Configuring Bungeecord

You must have a bungeecord network with at least 2 servers set up for this to work.

1. Copy the BetterPortals JAR file (the same one used for Bukkit) to the ``plugins`` directory of your Bungeecord server.
2. Run the server, then shut it down.
3. Go to the ``plugins/BetterPortals`` and edit ``config.yml``.
4. Change the ``serverPort`` to a port of your choosing, or leave it as it is. This port MUST be open for the bungeecord servers to access.
5. **Set `bindAddress` to `127.0.0.1`** NOT DOING THIS MAKES YOU VULNERABLE TO THE EXPLOIT OUTLINED ABOVE
6. Copy the text inside the quotes next to ``key`` and paste it somewhere for the next step.
7. Save and restart the server.

# Configuring the Bukkit/Spigot Servers

For each server that you need to be the origin *or* the destination server for a cross-server portal, you need to follow the steps below.

1. Install the BetterPortals JAR file (must be the same version as on the bungeecord server) to the ``plugins`` folder.
2. Start/Restart the server.
3. Open ``config.yml`` and head down to the ``proxy`` section.
4. Change ``enableProxy`` to ``true``.
5. Change ``proxyAddress`` to `127.0.0.1`.
6. Change ``proxyPort`` to the correct port if you changed yours.
7. Change `serverName` to the name of this server in the bungeecord config.
8. Put your key from earlier into the ``key`` box.
9. Type ``/bp reload`` in the console, and it should connect successfully.

# Adding Cross-Server Portals

NOTE: Before you create a cross-server portal, *make sure that the origin and destination servers are on the same game version*.
Otherwise you will have issues.

1. Go to the destination server, and select the destination of the portal using the portal wand, then run `/bp destination`.
2. Go back to the origin server, and select the origin of the portal using the portal wand, then run `/bp origin`.
3. Run `/bp linkexternal` to link the portals. This *must* be run on the origin server of the portal to link correctly.

You've now created a cross-server portal :)

To make a 2-way portal, you must create the other direction manually.