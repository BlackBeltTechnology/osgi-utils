# AGENTS.md — `osgi-impl/src/main/java/hu/blackbelt/osgi/utils/internal/impl`

OSGi component implementations of the tracker managers, plus a static service lookup helper.

| File | Purpose |
| --- | --- |
| `BundleTrackerManagerImpl.java` | Component implementing `BundleTrackerManager`. Handles `STARTED`, `STOPPING` and `STOPPED` bundle events under a `lock`. `toUnregister` removes `bundleContext.getBundle()` (the manager's own bundle), not its `input`, from `processedStartedBundles`; on stop events `bundleChangedInternal` already removed the event bundle. `unregisterBundleCallback` throws NoSuchElementException for an unknown key. |
| `ConfigurationTrackerManagerImpl.java` | Component implementing `ConfigurationTrackerManager`, registering a `SynchronousConfigurationListener` in `activate`. `getConfiguration` lists all configurations on each update or location event and logs an exception only at trace level. `unregisterConfigurationCallback` calls `deleteCallbacks.get(key)` without a null check. |
| `OsgiUtil.java` | Static `getServiceFromOsgi(Class)`, which looks up a service through `FrameworkUtil.getBundle` and the bundle context. It throws `RuntimeException` when the bundle, context or service is missing. Its Javadoc says to use it only when there is no other option. |
