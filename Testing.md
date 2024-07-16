# Testing

This repository includes automated tests for the scripts using [Bats (Bash Automated Testing System)](https://github.com/bats-core/bats-core) along with helper libraries: `bats-assert`, `bats-mock`, and `bats-support`. The tests are located in the `test` directory.

## Prerequisites
Ensure you have cloned the repository with its required submodules, which should be located under the `test` and `test/test_helper` directories:
- `bats-core`
- `bats-assert`
- `bats-mock`
- `bats-support`

1. **Clone the repository with submodules**:

    ```bash
    git clone --recurse-submodules git@github.com:acep-uaf/camio-meter-streams.git
    ```

    If you have already cloned the repository without submodules, you can initialize and update them with:

    ```bash
    git submodule update --init --recursive
    ```

## Running the Tests
1. **Navigate to the project directory**:

    ```bash
    cd /path/to/camio-meter-streams/cli_meter
    ```

2. **Run all the tests**:

    ```bash
    bats test
    ```

## Adding New Tests
1. **Create a New Test File**: 
   Add a new test file in the `test` directory with the `.bats` extension.

    ```bash
    touch test/new_test.bats
    ```

2. **Write Your Tests**: 
   Use the Bats syntax to write your tests. Here's an example:

    ```bash
    @test "Example test" {
        run command_to_test
        [ "$status" -eq 0 ]
        [ "$output" = "expected output" ]
    }
    ```

3. **Run the Tests Locally**: 
   Ensure your tests pass locally before pushing your changes.

    ```bash
    bats test/new_test.bats
    ```

## Running Tests on Pull Requests with GitHub Actions
The repository is already configured to run tests automatically on pull requests using GitHub Actions. Whenever you push changes or open a pull request, the tests in the `test` directory will be executed automatically. 

This ensures that all changes are verified before being merged into the main branch. 

Simply commit and push your changes, and the GitHub Actions workflow will handle the rest.