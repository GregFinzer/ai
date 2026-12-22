# GitHub Actions Continuous Integration Continuous Deployment

## README.md
* Display the coverage on the README.md
* Display the build status for develop, qa, and main on the README.md
* Add links to the test results for develop and qa on the README.md
* When a PR is created, increment the revision of the application version.

## General PR Validation Workflow
* Collect Coverage. Coverage should be 90% to be able to merge a PR. 
* Unit Tests should be run when a PR is created.
* CodeQL must pass
* Gitleaks must pass

## Rust PR Validation Workflow
If using Rust add these options to the General PR Validation Workflow
* Use these options for clippy
    ```text
    cognitive-complexity-threshold = 21
    too-many-arguments-threshold = 5
    too-many-lines-threshold = 50
    excessive-nesting-threshold = 4
    type-complexity-threshold = 250
    ```
* Run these commands    
    ```bash
    cargo fmt --all -- --check
    cargo clippy --workspace --all-targets --locked -- -D warnings
    cargo audit
    ```
* Run the unit tests and enforce 90% coverage, CodeQL, and Gitleaks as required by the General PR Validation Workflow.

## C# PR Validation Workflow
If using C# add these options to the General PR Validation Workflow
* Use .NET/Roslyn analyzers and the `SonarAnalyzer.CSharp` NuGet package in all C# projects. Pin the analyzer version in the repository; a SonarQube server is not required.
* Use these analyzer options:

    | Metric | Rule | Maximum |
    | --- | --- | ---: |
    | Cognitive complexity | S3776 | 21 |
    | Method and constructor parameters | S107 | 5 |
    | Method lines of code | S138 | 50 |
    | Control flow nesting depth | S134 | 4 |
    | Class coupling (type-complexity alternative) | CA1506 (Type) | 250 |

* Configure the Sonar rule thresholds in `SonarLint.xml` using the installed analyzer version's parameter definitions, and configure `CodeMetricsConfig.txt` with `CA1506(Type): 250`. Include both files as `AdditionalFiles` in all projects (for example, via `Directory.Build.props`).
* Enable the rules in `.editorconfig`:

    ```ini
    [*.cs]
    dotnet_diagnostic.S3776.severity = error
    dotnet_diagnostic.S107.severity = error
    dotnet_diagnostic.S138.severity = error
    dotnet_diagnostic.S134.severity = error
    dotnet_diagnostic.CA1506.severity = error
    ```

* Class coupling measures unique referenced types; it is not the same as Clippy's type-complexity score. A custom Roslyn analyzer is required if an equivalent type-expression complexity metric is mandatory. Cognitive complexity, line counts and nesting can also differ between languages.
* Use the project's .NET 8 or newer SDK with NuGet Audit. Enable and commit `packages.lock.json` for all PackageReference projects before using locked restore mode. Audit direct and transitive dependencies at every severity; treat audit warnings (including failures to retrieve advisory information) as errors.
* Run these commands from the solution directory (specify the solution path explicitly if more than one solution or project is present):

    ```bash
    dotnet restore --locked-mode -p:NuGetAudit=true -p:NuGetAuditMode=all -p:NuGetAuditLevel=low -p:TreatWarningsAsErrors=true
    dotnet format --verify-no-changes --no-restore
    dotnet build --no-restore -warnaserror -p:RunAnalyzersDuringBuild=true -p:EnforceCodeStyleInBuild=true
    ```

* Fail PR validation if formatting, the analyzer build, or the dependency audit fails. Verify that configured rules reject code that exceeds each threshold; do not suppress warnings to pass validation.
* Run the unit tests and enforce 90% coverage, CodeQL, and Gitleaks as required by the General PR Validation Workflow.

## PR Merge Workflow
* Run Unit Tests, Integration Tests, and UI Automated Smoke Tests
* Run dependabot
* Publish test results for develop

## Merge to qa
* If all the tests ran successfully in develop, automatically create a PR to merge to QA.
* Unit Tests, Integration Tests, and the full suite of UI Automated Tests must pass when merging from the develop branch to the qa branch.

## Merge to main
* If all the tests pass for QA, automatically merge to QA, and then create a PR and automatically merge to main.
* After merging to main.
    * Create a tag with the same version as the application version.  
    * Create a release with all the commit messages since the last tag for the description as bullet points.  Put a link to the QA test results in the description.  Handle that this might be the first release.
        
## Dependabot
* Configure Dependabot to check dependencies daily and GitHub Actions dependencies weekly.