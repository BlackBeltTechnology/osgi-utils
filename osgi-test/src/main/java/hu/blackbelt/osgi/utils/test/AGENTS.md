# AGENTS.md — `osgi-test/src/main/java/hu/blackbelt/osgi/utils/test`

Main sources of the OSGi test mock: reflection helpers and the `MockOsgi` lifecycle and reference injector used by unit tests.

| File | Purpose |
| --- | --- |
| `BeanUtil.java` | Reflection helpers returning Guava-style `Function`s: `callMethod(target, ...)` invokes a `Method`; `setField(target, value)` sets a `Field` with `setAccessible(true)` and restores the previous flag. Exceptions are rethrown by `@SneakyThrows`. Private constructor. |
| `MockOsgi.java` | Final class with private constructor. Calls `@Activate`/`@Deactivate` methods (OSGi DS and Felix SCR) via `activate`/`deactivate`; injects via `setReferences`. Bug: `checkNotNull(name.isPresent(), …)` in `callBind*`/`callUnbind*` checks a boolean, so it never fires; an empty name throws at `name.get()` when the instance type matches. `callUnbind*` also read `bind()` for the method name. |
