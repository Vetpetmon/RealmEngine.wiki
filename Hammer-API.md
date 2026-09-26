## Hammertime & Oversized Tools:
As of Realmengine v4.0, Hammertime has been merged into RealmEngine, just without the items. (API-only) 
While it is up to *individual mods* to implement the features of Hammertime, RealmEngine provides the core functionality for oversized tools and weapons.

### Adding Your Own Hammers
(Mod devs)

*This guide implies you already have a tool tier defined in your mod and item registration subscribed to.*

Adding your own hammers is quite easy, we'll start by defining our custom hammer in our item registries:
```java
public static final RegistryObject<Item>
        CUSTOM_HAMMER =  ITEMS.register("custom_hammer",  () -> RealmEngine.newHammer(Tiers.CUSTOM_TIER));
```
Alternatively, you can create a new hammer directly:
```java
public static final RegistryObject<Item>
        CUSTOM_HAMMER =  ITEMS.register("custom_hammer",  () -> new HammerItem(tier, 8,-2.9f, new Item.Properties().stacksTo(1), 0)); //Modify that last int if you want to go beyond 3x3 mining
```
It's recommended to handle these registries on a conditional statement that checks if 
***RealmEngine*** is loaded.

Now, it is registered into the game, but we aren't done yet! 
In your mod's datapack folder, create a folder named `weapon_attributes`, 
and create a file inside of it named `custom_hammer.json`, with the following contents:
```json
{
    "parent": "realmengine:hammer"
}
```
***Hammertime!*** provides a combo for Hammer-type weapons for Better Combat.

Once these are done, you can use datagen or manually create the item model 
in your mod's assets folder, using the `heldhammer` as a parent model.
```json
{
  "parent": "realmengine:item/heldhammer",
  "textures": {
    "layer0": "mymod:item/custom_hammer"
  }
}
```
Now, all that is left is a lang file entry, adding it to the 
`realmengine:hammers` tag (Which gets added to `minecraft:pickaxes` automatically), 
and adding in your texture. It's that easy!