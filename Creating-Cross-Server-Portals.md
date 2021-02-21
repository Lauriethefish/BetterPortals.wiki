This guide will show you how to set up the plugin to create cross-server portals

WARNING: Cross-server portals are still a new-ish feature and you may experience issues. Proceed with caution.

# Configuring Bungeecord

You must have a bungeecord network with at least 2 servers set up for this to work.

1. Copy the BetterPortals JAR file (the same one used for Bukkit) to the ``plugins`` directory of your Bungeecord server.
2. Run the server, then shut it down.
3. Go to the ``plugins/BetterPortals`` and edit ``config.yml``.
4. Change the ``serverPort`` to a port of your choosing, or leave it as it is. This port MUST be open for the bungeecord servers to access.
5. If your lobby servers are *on the same machine* and not in a pterodactyl container, feel free to change ``bindAddress`` to ``127.0.0.1``.
6. Copy the text inside the quotes next to ``key`` and paste it somewhere for the next step.
7. Save and restart the server.

# Configuring the Bukkit/Spigot Servers

For each server that you need to be the origin *or* the destination server for a cross-server portal, you need to follow the steps below.

1. Install the BetterPortals JAR file (must be the same version as on the bungeecord server) to the ``plugins`` folder.
2. Start/Restart the server.
3. Open ``config.yml`` and head down to the ``proxy`` section.
4. Change ``enableProxy`` to ``true``.
5. Change ``proxyAddress`` to the address of your proxy server. If this is on the same machine, put in ``127.0.0.1``, if in a pterodactyl container, use the external IP of your server.
6. Change ``proxyPort`` to the correct port if you changed yours.
7. Put your key from earlier into the ``key`` box.
8. Type ``/bp reload`` in the console, and it should connect successfully.

# Adding Cross-Server Portals

NOTE: Before you create a cross-server portal, *make sure that the origin and destination servers are on the same game version*.
Otherwise you will have issues.

1. Go to the destination server, and select the destination of the portal using the portal wand, then run `/bp destination`.
2. Go back to the origin server, and select the origin of the portal using the portal wand, then run `/bp origin`.
3. Run `/bp linkexternal` to link the portals. This *must* be run on the origin server of the portal to link correctly.

You've now created a cross-server portal :)

To make a 2-way portal, you must create the other direction manually.