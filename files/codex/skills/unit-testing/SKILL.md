---
name: unit-testing
description: Always run this skill for any backend code. This skill provides a general framework on how to unit test code.
---

1. Ensure each test only tests for one outcome. If a method has multiple cyclomatic paths, there should be multiple tests to cover each path.
2. Name tests according to method and outcome.
3. Do not ever delete failing tests. Failing tests should be a result of either a new test that hasn't been fully written, or a change in method behaviour. Fix the test instead.
4. Ensure that all possible values are tested. If there are bounded values, you only need to test 2 values at both sides, one in-boundary and one out-boundary. Else, values that represent the entire range of values will do.
