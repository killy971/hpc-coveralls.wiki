Update description to suggest installing a fixed version (ex.: `cabal install hpc-coveralls-0.1.2`) as there might be breaking changes in the future.

- 0.2
  - :white_check_mark: additional CI services support
  - :white_check_mark: bug fix for mix file discovery
  - :white_check_mark: parse and display response from coveralls.io
  - :white_check_mark: add CHANGELOG.md
- 0.3
  - add options for (non-)verbose output, etc.
  - test with multiple GHC versions
  - test with QuickCheck
  - prevent double compilation (use hpc-coveralls dependency for test suite)
  - check if possible to restrict export while still being able to test non-exported functions
  - (maybe) add support for .hpc-coveralls configuration file
    - configure list of test output patterns for run-cabal-test
  - improve hackage documentation format
- 0.x
  - if coveralls.io adds support for partial line coverage, make the necessary changes to hpc-coveralls
  - submit to Stackage