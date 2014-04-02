inspired by `http://vimeo.com/53581800`, `http://blog.stevensanderson.com/2009/08/24/writing-great-unit-tests-best-and-worst-practises/` and other fine sources
# Purpose of unit tests
* high internal quality
* not necessarily end-to-end (external quality)
# Basic principles
* a test is a specification of behavior
* a test is a valuable asset and as such should be treated as first class citizen of our code
* writing a test is not a one-time activity, therefore concentrate on the important tests – what do you really need to test (see test method names)
# Basic structure of tests
```C
// **given** data and/or context
 UA_DateTime arg = UA_NULL;
// **when** contract is fullfilled correctly by function
 UA_Int32 storageSize = UA_DateTime_calcSize(&arg);
// **then** this behaviour should be observed
 ck_assert_int_eq(storageSize, 8);
```
# How to write good tests

## Concentrate on one feature in a single test
* split valid / invalid 
* split happy-path / error-path

## Readability is the king 
* Use speaking defines instead of simple values (do not teach the API)
* Test shall tell the whole story

## Test method names are important
* Use describing names! A good name tells which part of the system fails if the test fails. 
* UA_DateTime_test tells nothing, use something like UA_DateTime_calcSize_NullArgumentShouldReturnStorageSize 
