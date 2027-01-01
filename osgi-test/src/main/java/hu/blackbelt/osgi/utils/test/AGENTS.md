# AGENTS.md — `osgi-test/src/main/java/hu/blackbelt/osgi/utils/test`

Main sources of the OSGi test mock: reflection helpers and the `MockOsgi` lifecycle and reference injector used by unit tests.

| File | Purpose |
| --- | --- |
| `BeanUtil.java` | Reflection helpers returning Guava-style `Function`s: `callMethod(target, ...)` invokes a `Method`; `setField(target, value)` sets a `Field` with `setAccessible(true)` and restores the previous flag. Exceptions are rethrown by `@SneakyThrows`. Private constructor. |
| `MockOsgi.java` | Final `@Getter @Setter` class with private constructor. Calls OSGi and Felix SCR `@Activate`/`@Deactivate` methods via `activate(object[, param])` and `deactivate(...)`, and injects references via `setReferences(object, instances...)`. Bug: `checkNotNull(name.isPresent(), …)` in the four `callBind*`/`callUnbind*` functions checks a boolean, so a missing name never fails. |
</content>
