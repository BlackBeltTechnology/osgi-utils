# AGENTS.md — `osgi-api/src/main/java/hu/blackbelt/osgi/utils/osgi/api`

Public API of the OSGi utilities: callback and tracker interfaces, bundle and property helpers, service caches, and value objects for configuration events.

| File | Purpose |
| --- | --- |
| `AbstractOsgiClassBasedCache.java` | Abstract class-keyed cache that should drop entries when their bundle changes. `bundleChangedInternal` collects the cached instances and calls `instances.remove(instance)`, which uses the instance as key, so no entry is removed. |
| `BundleCallback.java` | Callback for bundle registration and unregistration: `accept(Bundle)` and `process(Bundle)`, which returns a `Thread`. The Javadoc covers only `accept`. |
| `BundleDelegatingClassLoader.java` | `ClassLoader` that delegates class and resource lookup to a `Bundle`. `findClass` calls `loadClass`. `findResources` returns an empty enumeration when the bundle returns `null`. |
| `BundleTrackerManager.java` | Interface for bundle callbacks: `registerBundleCallback` with or without a `Predicate<Bundle>` filter, and `unregisterBundleCallback(key)`. The register callback runs on existing bundles first, then on later registrations; the unregister callback runs on unregistration. |
| `BundleUtil.java` | Static helpers for bundle headers and entries: `hasHeader`, `getHeaderValues`, `getHeaderEntries` (parses `key=value;key=value,...`, throws `IllegalArgumentException` on a bad pair), `hasResources`, and copy helpers to `getDataFile`. `copyBundlePathToPersistentStorage` ignores `FileNotFoundException` and skips zero-length files, because it tests `available() > 0`. |
| `ClassBasedCache.java` | Interface with `getInstance(C clazz)`, which returns the cached instance or `null`. |
| `ConfigurationCallback.java` | Callback for configuration changes: `accept(ConfigurationInfo)` and `process(ConfigurationInfo)`, which returns a `Thread`. |
| `ConfigurationInfo.java` | Value object for one configuration event: `configurationPid`, `configurationFactoryPid`, `properties` and `ConfigEventType` (`CREATE`, `UPDATE`, `UPDATE_LOCATION`, `DELETE`). `equals` calls `getConfigurationPid().equals` and `getConfigurationFactoryPid().equals`, and `hashCode` calls `getConfigurationPid().hashCode`, so a null pid throws NullPointerException. |
| `ConfigurationTrackerManager.java` | Interface for configuration callbacks: `registerConfigurationCallback` with create, update and delete callbacks and a `Predicate<ConfigurationInfo>` filter, and `unregisterConfigurationCallback(key)`. |
| `DefaultServiceReady.java` | Class with an empty constructor that implements the `ServiceReady` marker. |
| `PropertiesUtil.java` | Static converters for OSGi property values: `toBoolean`, `toLong`, `toInteger`, `toDouble`, `toObject`, `toStringArray` and `toMap`. `toObject` and `toStringArray` cast to `Object[]`, so a primitive array throws ClassCastException. The `toMap` Javadoc says `foo=` is ignored, but it maps `foo` to null. |
| `ServiceCache.java` | Class-keyed service cache ordered by service ranking: `find(Class)`, `find(String)`, `bindService`, `unbindService`, `openTracker` and `closeTracker`. `closeTracker` throws NullPointerException when `openTracker` was not called. The private `addToCache()` is empty. |
| `ServiceCacheByProperty.java` | Service cache keyed by a property `K` from `inspector`, ordered by `ranker` (default is the service.ranking property). `unbindService` recomputes the rank with `ranker` instead of reading the stored rank, and throws NullPointerException when the reference was never bound. |
| `ServiceCallback.java` | Callback `apply(ServiceReference, Object instance)` for service registration events. |
| `ServiceReady.java` | Marker interface `ServiceReady` with no members, for services that wait until another service is ready. |
| `StaticServiceReference.java` | Helper that gets a service from a bundle's context. The constructor calls `getServiceReference` and `getService` without a null check, and `close` calls `ungetService`. `FluentStaticServiceReference.access` and `consume` wrap a call in try-with-resources. |
