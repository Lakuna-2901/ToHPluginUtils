# Changelog

## 1.0-lakuna.1 (2026-12-04)
Paper 1.21.1 / Java 21 port of ZerothAngel/ToHPluginUtils 1.0-SNAPSHOT (Apache-2.0).
Library dependency of the PowerTool revival; not a plugin by itself.
- org.bukkit:bukkit 1.7.10 -> io.papermc.paper:paper-api 1.21.1 (dead bukkit.org repo replaced with the PaperMC repo), Java 7 -> 21, compiler plugin 2.3.2 -> 3.13.0.
- Excluded the Ebean/JPA support classes from compilation (ToHDatabaseUtils, ToHNamingConvention, ToHSchemaVersion, transaction/AvajeTransactionStrategy, transaction/RetryingAvajeTransactionStrategy): Bukkit's bundled Ebean (com.avaje.ebean / javax.persistence) was removed from the server long ago, so these can neither compile nor run today. Nothing else in the library referenced them.
- MojangUuidResolver: the cache field is now typed LoadingCache (it always held one; Cache.get(key) does not exist in modern Guava, so the old declaration no longer compiled).
- Note: the test tree does not compile (its MyPlugin test helper overrides JavaPlugin.getDatabase(), an Ebean-era API that no longer exists), so installs here skip test compilation. The main sources build clean.
