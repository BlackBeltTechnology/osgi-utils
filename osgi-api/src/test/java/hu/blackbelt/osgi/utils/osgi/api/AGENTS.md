# AGENTS.md — `osgi-api/src/test/java/hu/blackbelt/osgi/utils/osgi/api`

Tests for the OSGi API helpers: a plain JUnit test and a Pax Exam integration test.

| File | Purpose |
| --- | --- |
| `BundleUtilTest.java` | JUnit 4 test of the `BundleUtil` header helpers, with Mockito-mocked `Bundle`s. Covers `getHeaderValues` keeping empty trailing values, and `getHeaderEntries` parsing quoted values and throwing `IllegalArgumentException` on a malformed pair. |
| `UnpackFilesFromBundleTest.java` | Pax Exam integration test. Copies files from bundle `osgi-api-test` with `copyBundleFileToPersistentStorage` and `copyBundlePathToPersistentStorage`. The container loads `target/classes` and `target/test-classes`. |
