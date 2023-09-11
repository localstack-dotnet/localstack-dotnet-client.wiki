Thank you for your interest in contributing to LocalStack.NET! Community contributions are vital in enhancing the library, and we appreciate your efforts. This page provides guidelines on building the project, using sandbox applications, and running tests.

### Building the Project

To build the project, use the following commands based on your operating system:

Windows

```
build.ps1
```

Linux

```
./build.sh
```

### Sandbox Applications

The LocalStack .NET repository includes several sandbox console applications located in [tests/sandboxes](https://github.com/localstack-dotnet/localstack-dotnet-client/tree/master/tests/sandboxes). These applications serve both as testing tools and as examples.

These sandbox applications showcase various initialization methods for `LocalStack.Client` and `LocalStack.Client.Extensions` and demonstrate common AWS applications. If you're looking to contribute or experiment with the library, these sandbox applications provide a safe environment to do so. Ensure you have the necessary software dependencies installed to run these applications.

To interact with a LocalStack container, use the [LocalStack.Container](https://github.com/localstack-dotnet/localstack-dotnet-client/tree/master/tests/sandboxes/LocalStack.Container) console application. This application leverages [testcontainers-dotnet](https://github.com/testcontainers/testcontainers-dotnets) to initialize LocalStack. Start the LocalStack.Container application first, then run any of the sandbox applications to experiment.

### Running Tests

Before submitting your contributions, it's crucial to run tests to ensure code quality and functionality. To execute the tests, use the commands below:

Windows

```
build.ps1 --target=tests
```

Linux

```
./build.sh --target=tests
```