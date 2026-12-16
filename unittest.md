In Python's unittest framework, methods inside a TestCase subclass fall into two main categories: assertion methods (used to check conditions and verify results) and setup/teardown lifecycle methods (used to prepare and clean up your test environment).

1. Core Assertion Methods

These are the most commonly used methods to verify expected outcomes:

Method	Checks that...
assertEqual(a, b)	a == b
assertNotEqual(a, b)	a != b
assertTrue(x)	bool(x) is True
assertFalse(x)	bool(x) is False
assertIs(a, b)	a is b (exact same object in memory)
assertIsNot(a, b)	a is not b
assertIsNone(x)	x is None
assertIsNotNone(x)	x is not None
assertIn(a, b)	a in b
assertNotIn(a, b)	a not in b
assertIsInstance(a, b)	isinstance(a, b)
assertNotIsInstance(a, b)	not isinstance(a, b)


2. Numeric & Collection Comparisons

Use these when comparing numbers, floats, strings, or lists:

Method	Checks that...
assertAlmostEqual(a, b)	round(a - b, 7) == 0 (useful for floating-point math)
assertNotAlmostEqual(a, b)	round(a - b, 7) != 0
assertGreater(a, b)	a > b
assertGreaterEqual(a, b)	a >= b
assertLess(a, b)	a < b
assertLessEqual(a, b)	a <= b
assertRegex(s, r)	Regex search r matches string s
assertNotRegex(s, r)	Regex search r does not match string s
assertCountEqual(a, b)	a and b contain the same elements in any order


3. Exception, Warning, and Log Assertions

Usually used as context managers (with self.assertRaises(...):) to verify that code fails when it is supposed to:

Method	Checks that...
assertRaises(exc)	The code block raises the exception exc
assertRaisesRegex(exc, r)	Raises exc and its error message matches regex r
assertWarns(warn)	The code block triggers warning warn
assertWarnsRegex(warn, r)	Triggers warn and its message matches regex r
assertLogs(logger, level)	The code block logs at least one message on logger at level
assertNoLogs(logger, level)	The code block logs no messages on logger at level


4. Setup, Teardown, and Control Methods

These lifecycle methods manage state before and after your tests run:

Method	Purpose
setUp()	Runs before each individual test_* method
tearDown()	Runs after each individual test_* method
setUpClass()	Class method (@classmethod) that runs once before all tests in the class
tearDownClass()	Class method (@classmethod) that runs once after all tests in the class
subTest(**params)	Context manager allowing multiple assertions inside a loop without stopping on the first failure
skipTest(reason)	Skips the current test and logs reason
fail(msg=None)	Immediately fails the test unconditionally with an optional message
