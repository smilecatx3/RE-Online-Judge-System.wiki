A test set contains one ore more test cases, and an optional timeout (in millisecond) for running a
test case. A test case consists of one or more inputs, and only one output. The test set is written
in a json file with the following format:

```
{
    "inputs" : [
        [FIRST_TEST_CASE_INPUTS],
        [SECOND_TEST_CASE_INPUTS],
        ...
    ],

    "outputs" : [
        FIRST_TEST_CASE_OUTPUT,
        SECOND_TEST_CASE_OUTPUT,
        ...
    ],

    "timeout" : MILLISECONDS
}
```

Note that the timeout for running a test case is set to the system global timeout if it is not
specified in the test set.

For example, the following test set contains two test cases. Each test case has two inputs and one
output. The timeout for each test case is set to 1000 ms.

```json
{
    "inputs" : [
        ["input_1-1", "input_1-2"],
        ["input_2-1", "input_2-2"]
    ],

    "outputs" : [
        "output_1",
        "output_2"
    ],

    "timeout" : 1000
}
```

Note that you should escape the special characters such as '"' or '\n'.
