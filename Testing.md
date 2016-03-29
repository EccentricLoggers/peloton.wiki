### Build and Run Unit Test Cases

By default, all the test cases are run under [Valgrind](https://github.com/cmu-db/peloton/wiki/Valgrind). To run all the unit test cases :

```
make check -j4
```

To run only a particular test under Valgrind (once it has already been built) :

```
valgrind --leak-check=yes --trace-children=yes --track-origins=yes ./build/tests/sample_test
```