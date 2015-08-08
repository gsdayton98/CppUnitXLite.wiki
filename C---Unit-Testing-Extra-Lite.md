Welcome to the CppUnitXLite wiki!

When Michael Feathers create CppUnitTest, he shortly after declared it too big and complicated, and created CppUnitLite.  That product, though, relied on macros, and even it seemed bloated because it didn't take advantage of C++ polymorphism and templates.

CppUnitXLite takes off from where CppUnitLite left off.  I created it as an independent project because the fundamental interface of CppUnitXLite is just different enough to make it incompatible with CppUnitLite.  For example, CppUnitLite test parameters for test collection name and test name are reversed compared to other popular testing packages.

C++ unit testing is different from testing in other languages.  Because it is a compiled and lin
