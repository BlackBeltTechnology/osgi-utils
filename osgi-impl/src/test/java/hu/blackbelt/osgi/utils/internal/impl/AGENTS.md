# AGENTS.md — `osgi-impl/src/test/java/hu/blackbelt/osgi/utils/internal/impl`

Unit tests for the tracker manager implementations, with Mockito mocks for OSGi types.

| File | Purpose |
| --- | --- |
| `BundleTrackerManagerImplTest.java` | JUnit 4 test of `BundleTrackerManagerImpl` with mocked `Bundle`s and `BundleContext`. Covers register and unregister for existing bundles, bundle state changes, and the `Test=true` header filter. |
| `ConfigurationTraclerManagerImplTest.java` | JUnit 4 test of `ConfigurationTrackerManagerImpl` create, update, location-update and delete events with mocked `Configuration`s. In `setUp` the second `getFactoryPid` stub replaces the first, so `getPid` is never stubbed on three event mocks that no test uses. `testCreateUpdateDeleteWithTwoConfigurationExists` sorts `capturedCreates` instead of `capturedDeletes`. |
