# Aria's Budget Tracker

This document outlines how to replicate the development environment for Aria's Budget Tracker.

## SDKs & Tools

1.  **Install .NET SDK Version 8:** Download and install the .NET SDK 8 from the official Microsoft page: [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
2.  **Install Git:** Download and install Git from the official Git website: [Git](https://git-scm.com/).

## Clone the Repository

Run the following command to clone the repository to your local machine:

```bash
git clone https://github.com/HarperCC101/CS690-FinalProject.git
```

## Testing the Application

1. Run the following command to clone the repository to your local machine:

    ```bash
    git clone https://github.com/HarperCC101/CS690-FinalProject.git
    ```

2. Navigate to the directory containing `CS690-FinalProject`.

3. Navigate to the repository **Root** directory:

    ```bash
    cd CS690-FinalProject
    ```

4. Navigate to the repository **Test** directory:
    ```bash
    cd Test
    ```

5. Run the `test` command:
    ```bash
    dotnet test
    ```
If you see "Passed!" and a summary of passing tests, you have successfully set up the development environment.

## Running the Application

1. Run the following command to clone the repository to your local machine:

    ```bash
    git clone https://github.com/HarperCC101/CS690-FinalProject.git
    ```

2. Navigate to the directory containing `CS690-FinalProject`.

3. Navigate to the repository **Root** directory:

    ```bash
    cd CS690-FinalProject
    ```

4. Navigate to the repository **BudgetApp** directory:
    ```bash
    cd BudgetApp
    ```

5. Run the `run` command:
    ```bash
    dotnet run
    ```

## Development

The `master` branch of this repository is protected, so direct commits are not allowed. To contribute to the project, please follow these steps:
1. Create Branch
2. Make Changes
3. Test Locally
4. Commit & Push Branch
5. Create Pull Request

## Making a Release

Navigate to the repository root:
```bash
cd CS690-FinalProject
```

Publish the Application:
```bash
dotnet publish
```

Create a zip archive of the published files:
```bash
zip -r my-budget-app.zip *
```

Publish Release.

## Support

If you encounter any issues while using the application, please open an issue on the [GitHub Issues](https://github.com/HarperCC101/CS690-FinalProject/issues) page of this repository.

---

Thank you for using Aria's Budget Tracker!
