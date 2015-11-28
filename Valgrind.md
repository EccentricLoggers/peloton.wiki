## Valgrind

Valgrind is useful for performing dynamic analysis. Valgrind tools can automatically detect many memory management and threading bugs, and profile Peloton in detail.

## Memory Leaks

Here's the command for using [memcheck](http://valgrind.org/docs/manual/mc-manual.html) for detecting common memory errors.

	valgrind --trace-children=yes --track-origins=yes peloton -D ./data

	valgrind --trace-children=yes --track-origins=yes ./test/catalog_test

## Profiling

Here's the command for using [callgrind](http://valgrind.org/docs/manual/cl-manual.html) for profiling Peloton.

        valgrind --tool=callgrind --trace-children=yes ./src/peloton -D data &> /dev/null &

        pg_ctl -D ./data stop

You can use [kcachegrind](http://kcachegrind.sourceforge.net/html/Home.html) for viewing the collected profile files (i.e. the `callgrind.out.*` files).

        kcachegrind
