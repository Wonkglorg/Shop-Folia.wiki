# Developer API

The Shop API provides access to shop data, player profiles, shop
management, and shop-related events.

## Installation

Add the JitPack repository and Shop-Folia dependency to your
`build.gradle`:

``` gradle
repositories {
    maven {
        name = "jitpack.io"
        url = "https://jitpack.io"
    }
}

dependencies {
    compileOnly "com.github.Wonkglorg:Shop-Folia:<release-version>"
}
```

Replace `<release-version>` with the desired release version.

------------------------------------------------------------------------

## Shop Service

Shop access is provided through Bukkit's **Services Manager**.

The `ShopService` is the main entry point for interacting with the Shop
API and is required to access most shop-related data.

### Retrieving the Shop Service

``` java
ShopService shopService = getServer()
        .getServicesManager()
        .load(ShopService.class);
```

It is recommended to retrieve and store the service during plugin
initialization.

------------------------------------------------------------------------

## Shop Management

Shops can be retrieved in several ways using the `ShopManager`.

### Get All Shops Owned by a Player

Returns all shops belonging to the specified player UUID.

``` java
List<AbstractShop> shops = shopService
        .getShopManager()
        .getShops(playerUuid);
```

### Get All Shops in a Chunk

Returns all shops located within the specified chunk.

``` java
List<AbstractShop> shops = shopService
        .getShopManager()
        .getShops(chunk);
```

### Get Shop by Container

Retrieves a shop associated with a specific container location.

``` java
AbstractShop shop = shopService
        .getShopManager()
        .getShopByContainer(location);
```

### Get Shop by Sign

Retrieves a shop associated with a specific shop sign location.

``` java
AbstractShop shop = shopService
        .getShopManager()
        .getShopBySign(location);
```

### Get Shop by Chest Container

Shops can use double chests as their inventory containers. Each half can
be queried independently.

**Get shop using its primary container:**

``` java
AbstractShop shop = shopService
        .getShopManager()
        .getShopIfPrimaryContainer(location);
```

**Get shop using its secondary container:**

``` java
AbstractShop shop = shopService
        .getShopManager()
        .getShopIfSecondaryContainer(location);
```

------------------------------------------------------------------------

## Player Profiles

Each player has an associated `PlayerProfile` containing player-specific
shop data.

Profiles can be retrieved for both online and offline players.

### Retrieve a Player Profile

``` java
PlayerProfile profile = shopService.getProfile(player);
```

The returned profile provides access to the player's shop-related
information.

------------------------------------------------------------------------

## Events

The Shop API provides six events that allow plugins to respond to shop
creation, destruction, inventory changes, and transactions.

### Shop Creation Lifecycle

Shop creation triggers the following events in order:

1.  **`PlayerCreateShopEvent`**

    Triggered when a player places a sign and enters the shop creation
    keyword.

2.  **`PlayerPreInitializeShopEvent`**

    Triggered when the item for the shop is being defined.

3.  **`PlayerPostInitializeShopEvent`**

    Triggered after the item has been defined and the shop is ready.

### Other Shop Events

#### `PlayerDestroyShopEvent`

Triggered when a player destroys a shop.

#### `PlayerResizeShopEvent`

Triggered when a player creates a double chest or destroys one half of
an existing double chest, changing the shop's inventory size.

#### `ShopTransactionEvent`

Triggered when a shop attempts to fulfill a transaction.

------------------------------------------------------------------------

## Shop Client State Handlers
Each shop sends unique packet states to the client viewing the shop based on multiple factors.

### SignUpdateHandler
Updates and sends the changed sign text to each user

### DisplayUpdateHandler
Updates visual item displays for each user

A Custom state handler can be registerd using 
```java
shopService.getShopManager().getShopClientManager().addListener(ShopClientListener);
```


