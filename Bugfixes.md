RealmEngine additionally contains Mixins patching several issues encountered from Minecraft's own code, which were encountered during Realmfall's development and live deployment. Here's a list of current bugfixes:

- PersistentEntitySectionManager: Fixed AIOOBE server crashes caused by other mods accessing data from off-threads via unsafe multi-threading.