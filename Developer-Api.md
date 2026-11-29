# Developer API

## Gradle
```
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

## Retrieve Shop Service
Shop access is provided via Bukkits Service Manager and is required to access most data.
```java
ShopService shopService = getServer().getServicesManager().load(ShopService.class);
```
###
Shops can be accessed and retrieved via various ways
```java
//get all shops a player owns
List<AbstractShop> shops = shopService.getShopManager().getShops(playerUuid);

//get all shops in a given chunk
List<AbstractShop> shops = shopService.getShopManager().getShops(chunk);

//get a specific shop based on the given block container
AbstractShop shop = shopService.getShopManager().getShopByContainer(location);

//get a specific shop based on the given shop sign
AbstractShop shop = shopService.getShopManager().getShopBySign(location);

//shops can be double chests where two signs can be placed onto, these can be checked distinctly by
AbstractShop shop = shopService.getShopManager().getShopIfPrimaryContainer(location);
AbstractShop shop = shopService.getShopManager().getShopIfSecondaryContainer(location);
```

### Player Profiles
Each player owns a PlayerProfile containing all shop relevant player data these can be retrieved via
```java
//for online and offline players
PlayerProfile profile = shopService.getProfile(player);
```


