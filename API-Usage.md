# API Usage and Examples

# Including the API

Here's how to add the BetterPortals API to a gradle project:
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.Lauriethefish:BetterPortals:0.8.0'
}
```

And maven:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
	<dependency>
	    <groupId>com.github.Lauriethefish</groupId>
	    <artifactId>BetterPortals</artifactId>
	    <version>0.8.0</version>
        <scope>provided</scope>
	</dependency>
</dependencies>
```

**NOTE:** If you use the API in your plugin, you should add it to the dependencies section of your `plugin.yml` as follows:
```yml
depend: [BetterPortals]
```

## Javadoc
Documentation of each class available in the API is available [here](https://javadoc.jitpack.io/com/github/Lauriethefish/BetterPortals/latest/javadoc/)

# Getting the API instance
The API is accessed through the [BetterPortalsAPI](https://javadoc.jitpack.io/com/github/Lauriethefish/BetterPortals/0.8.0/javadoc/com/lauriethefish/betterportals/api/BetterPortalsAPI.html) singleton. To get an instance of the API, call `BetterPortalsAPI.get()`.

```java
package com.someone;

import com.lauriethefish.betterportals.api.BetterPortalsAPI;

public class APIUser {
    private BetterPortalsAPI bpAPI;

    public APIUser() {
        try {
            this.bpAPI = BetterPortalsAPI.get();
        }   catch(IllegalStateException ex) {
            // BetterPortals is disabled
        }
    }
}
```

**NOTE:** Any API operations will throw `IllegalStateException` if the plugin is disabled.

# Examples

## Creating a portal
```java
public BetterPortal createAPortal(World world) {
    // When creating a portal, the coordinates should be in the exact center of the portal window.
    // This is on all three coordinates.
    // Since this portal is 2x3 in size, some of the coordinates aren't whole numbers in order to be the exact center.
    PortalPosition originPos = new PortalPosition(
            new Location(world, 0.5, 64.5, 0),
            PortalDirection.EAST
    );

    PortalPosition destinationPos = new PortalPosition(
            new Location(world, 500.5, 64.5, 0),
            PortalDirection.EAST
    );

    // When specifying the size of a portal, it should always be on the X and Y, regardless of the portals rotation
    // The Z coordinate is ignored
    BetterPortal portal = bpAPI.createPortal(
            originPos,
            destinationPos,
            new Vector(2.0, 3.0, 0.0)
    );

    return portal;
}
```

## Creating a 2 way Portal
Two way portals in BetterPortals are actually just two separate portals.
You could add these lines:
```java
BetterPortal portal = bpAPI.createPortal(
    destinationPos,
    originPos,
    new Vector(2.0, 3.0, 0.0)
);
```
to add a second portal going back to the origin in the example above.
This would make it a 2 way portal

## Removing a Portal
To remove a portal, simply call the `.remove(false)` method.

If you would also like to remove any portals going *to* the origin of the portal, call `.remove(true)`.

## Cross Server Portals
A cross server portal can be created by making your destination [PortalPosition](https://javadoc.jitpack.io/com/github/Lauriethefish/BetterPortals/0.8.0/javadoc/com/lauriethefish/betterportals/api/PortalDirection.html) using the cross-server constructor.

**NOTE:** You cannot create a cross-server portal from another server to your server currently - only from your server to another server.
This is because you'd have to send a message to the other server to actually register it.

```java
PortalPosition destinationPos = new PortalPosition(
    new Vector(500.5, 64.5, 0),
    PortalDirection.EAST,
    "myDestinationServer", // Must be connected to bungeecord and have BetterPortals, or the portal will not activate.
    "world" // Must be a valid world on the destination, or the portal will not activate.
);
```