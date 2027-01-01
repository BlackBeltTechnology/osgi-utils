# AGENTS.md — `osgi-impl/src/main/java/hu/blackbelt/osgi/utils/internal/impl`

OSGi component implementations of the tracker managers, plus a static service lookup helper.

| File | Purpose |
| --- | --- |
| `BundleTrackerManagerImpl.java` | Component implementing `BundleTrackerManager`. Handles `STARTED`, `STOPPING` and `STOPPED` bundle events under a `lock`. `toUnregister` calls `processedStartedBundles.remove(bundleContext.getBundle())`, which removes the manager's own bundle, not the stopped one. `unregisterBundleCallback` throws NoSuchElementException for an unknown key. |
| `ConfigurationTrackerManagerImpl.java` | Component implementing `ConfigurationTrackerManager`, registering a `SynchronousConfigurationListener` in `activate`. `getConfiguration` lists all configurations on each event and swallows every exception. `unregisterConfigurationCallback` calls `deleteCallbacks.get(key)` without a null check. |
| `OsgiUtil.java` | Static `getServiceFromOsgi(Class)`, which looks up a service through `FrameworkUtil.getBundle` and the bundle context. It throws `RuntimeException` when the bundle, context or service is missing. Its Javadoc says to use it only when there is no other option. |
