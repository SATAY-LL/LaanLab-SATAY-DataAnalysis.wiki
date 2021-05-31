## General

Type of tests:
* **Unit test**: testing of individual units of source code (scripts, functions, classes).
* **Integration test**: testing of a combination of individual units as a group.
* **Regression test**: re-running all tests to ensure that the previously developed and tested code still performes after a code change.

## Writing tests

## Executing tests
```
pytest
```


## Code coverage
Code coverage measures the percentage of code under tests. A good goal would be to have at least 80% of the code base under unit testing.

- Make use of [SonarCloud](https://sonarcloud.io/)

## Continuous Integration

- Use GitHub Actions for running tests (https://docs.github.com/en/actions/guides/building-and-testing-python)

### Resources
- https://realpython.com/python-testing/ 
- https://realpython.com/pytest-python-testing/
