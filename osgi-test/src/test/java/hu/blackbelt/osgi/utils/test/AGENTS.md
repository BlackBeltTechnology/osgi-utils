# AGENTS.md — `osgi-test/src/test/java/hu/blackbelt/osgi/utils/test`

JUnit 4 tests for the `MockOsgi` activation, deactivation and reference injection, one class per annotation family.

| File | Purpose |
| --- | --- |
| `FelixMockOsgiTest.java` | Tests `MockOsgi` with Felix SCR annotations (`@Activate`, `@Deactivate`, `@Reference`, `@References`). The class is `@Ignore`d, so none of its tests run. `referenceIterableFromReferencesAnnotationTest` and its inheritance variant read a reference and assert nothing. The deactivator method is named `detivate`. |
| `StandardMockOsgiTest.java` | Tests `MockOsgi` with OSGi DS annotations (`@Component`, `@Reference`, `@Activate`, `@Deactivate`). Not ignored, so it runs. `referenceIterableFromReferencesAnnotationTest` has no assertion. `callBindAndUnbindForReferenceTest` declares an unused `throws NoSuchFieldException`. |
