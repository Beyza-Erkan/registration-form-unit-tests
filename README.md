# Registration Form Unit Tests

Unit tests for the "Create New Account" form validation logic, written in Java with JUnit 5 and automated with GitHub Actions. Developed for the SENG324 Software Verification and Validation course.

[![Java CI](https://github.com/Beyza-Erkan/registration-form-unit-tests/actions/workflows/test.yml/badge.svg)](https://github.com/Beyza-Erkan/registration-form-unit-tests/actions)

## Overview

The `RegistrationForm` class validates the six fields of a sign-up form: first name, last name, e-mail, password, confirm password and date of birth. The test suite contains **25 test cases** designed with:

- **Equivalence Partitioning (EP)**: inputs are split into valid and invalid classes.
- **Boundary Value Analysis (BVA)**: tests at the edges of valid ranges (name length, password length, minimum age).

## Tech Stack

Java 25 · JUnit 5 · Maven · GitHub Actions

## Project Structure

```
src/
  main/java/org/example/
    RegistrationForm.java        # Validation logic
  test/java/org/example/
    RegistrationFormTest.java    # 25 JUnit 5 test cases
.github/workflows/test.yml       # CI workflow
pom.xml                          # Maven configuration
```

## Validation Rules

| Field | Rule |
|---|---|
| First / Last name | 2-50 characters, letters, spaces and hyphens only |
| E-mail | Exactly one `@`, valid domain, no spaces |
| Password | 8-64 characters, at least one uppercase letter, one digit and one special character |
| Confirm password | Must match the password |
| Date of birth | `dd/MM/yyyy` format, age between 13 and 120 |

## Test Cases

| ID | Scenario | Technique | Expected Result |
|---|---|---|---|
| TC-01 | All fields valid | EP (valid) | Registration succeeds |
| TC-02 | First name is null | EP (invalid) | Exception: cannot be empty |
| TC-03 | First name has 1 character | BVA (min - 1) | Exception: too short |
| TC-04 | First name has 2 characters | BVA (min) | Registration succeeds |
| TC-05 | First name has 51 characters | BVA (max + 1) | Exception: too long |
| TC-06 | First name contains digits | EP (invalid) | Exception: invalid characters |
| TC-07 | E-mail without `@` | EP (invalid) | Exception |
| TC-08 | E-mail contains a space | EP (invalid) | Exception |
| TC-09 | E-mail contains `@@` | EP (invalid) | Exception |
| TC-10 | Password has 7 characters | BVA (min - 1) | Exception: too short |
| TC-11 | Password without uppercase letter | EP (invalid) | Exception |
| TC-12 | Password without digit | EP (invalid) | Exception |
| TC-13 | Password without special character | EP (invalid) | Exception |
| TC-14 | Passwords do not match | EP (invalid) | Exception: do not match |
| TC-15 | Date of birth in wrong format | EP (invalid) | Exception: wrong format |
| TC-16 | User younger than 13 | BVA (age < 13) | Exception: too young |
| TC-17 | User exactly 13 years old | BVA (age = 13) | Registration succeeds |
| TC-18 | Date of birth is not a date | EP (invalid) | Exception: wrong format |
| TC-19 | Hyphenated last name | EP (valid) | Registration succeeds |
| TC-20 | Six malformed e-mail addresses (parameterized) | EP (invalid) | Exception for each |

TC-20 is a parameterized test that runs six times, which brings the total to 25 test executions.

## JUnit Features Used

- Lifecycle annotations: `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`
- Assertions: `assertEquals`, `assertThrows`, `assertDoesNotThrow`, `assertTrue`
- Parameterized tests: `@ParameterizedTest` with `@ValueSource`
- `@DisplayName` and `@Order` for readable, deterministic reports

## Run the Tests

Requirements: JDK 25 and Maven.

```bash
mvn clean test
```

## Continuous Integration

Every push and pull request to `main` triggers the GitHub Actions workflow in `.github/workflows/test.yml`. It sets up Java, runs `mvn clean verify` and uploads the Surefire test report as a build artifact.