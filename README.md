# qt-threadpool
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=NetResultsIT_qt-threadpool&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=NetResultsIT_qt-threadpool)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=NetResultsIT_qt-threadpool&metric=coverage)](https://sonarcloud.io/summary/new_code?id=NetResultsIT_qt-threadpool)
[![Coverage workflow](https://github.com/NetResultsIT/qt-threadpool/actions/workflows/coverage.yml/badge.svg)](https://github.com/NetResultsIT/qt-threadpool/actions/workflows/coverage.yml)

NR Simple Qt ThreadPool to distribute load of QObjects

This is a Qt class that allows the creation of a pool of threads
where QObjects can be moved in order to do their job in different threads.

Use doxygen on the source to see the documentation

## Tests
`src/unittest` and `ut` (Qt Test), each built with `qmake && make`. `scripts/coverage.sh <build dir>` builds both
with clang source-based coverage, runs them and writes the report of `src/` into the build folder (needs clang
and llvm; on Linux also `libclang-rt-dev`). The workflow `.github/workflows/coverage.yml` runs it on every push to
master and every pull request and sends the result to SonarQube Cloud.
