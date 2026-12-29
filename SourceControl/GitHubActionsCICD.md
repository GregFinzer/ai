# GitHub Actions Continuous Integration Continuous Deployment

## Create Branches
* Create a develop branch from main
* Create a qa branch from main

## Run Commands locally
* After clippy configuration, run clippy locally to ensure there are no issues.
* Run cargo audit locally to ensure there are no issues.

## README.md
* Add or edit the README.md to have a Pipelines as an H2 after the Description section
    * Display the coverage %
    * Display the build status for develop, qa, and main
    * Add links to the test results for develop and qa
    * Display the Publish documentation status
    * When a PR is created, increment the revision of the application version.

## General PR Validation Workflow
Setup this workflow
* Run cargo fmt
    ```bash
    cargo fmt --all -- --check
    ```
* All unit tests must pass.
* Collect Coverage. Coverage should be 90% to be able to merge a PR. 
* CodeQL must pass.  Use this as the configuration:
```yml
  codeql:
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      security-events: write
      actions: read
      packages: read
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: github/codeql-action/init@v4
        with:
          languages: rust,javascript-typescript
          build-mode: none
      - uses: github/codeql-action/analyze@v4
        with:
          output: sarif-results
      - name: Fail on CodeQL findings
        run: |
          # jq -e uses the last output as the exit status. Print each finding first.
          jq -se '
            [.[].runs[].results[]?] |
            (.[] | {ruleId, location: .locations[0].physicalLocation, message: .message.text}),
            (length == 0)
          ' sarif-results/*.sarif
```
* Gitleaks must pass
* Clippy must pass.  
    ```bash
        cargo clippy --workspace --all-targets --locked -- -D warnings
    ```
Use these options for clippy
    ```text
    cognitive-complexity-threshold = 21
    too-many-arguments-threshold = 5
    too-many-lines-threshold = 50
    excessive-nesting-threshold = 4
    type-complexity-threshold = 250
    ```
* Cargo audit must pass   
    ```bash
    cargo audit
    ```

## PR Merge Workflow
Setup this workflow.
* Run Unit Tests, Integration Tests, and UI Automated Smoke Tests
* Publish test results for develop

## Merge to qa
Setup this workflow.
* If all the tests ran successfully in develop, automatically create a PR to merge to QA.
* Unit Tests, Integration Tests, and the full suite of UI Automated Tests must pass when merging from the develop branch to the qa branch.
* Publish test results for qa

## Merge to main
Setup this workflow.
* If all the tests pass for QA, automatically merge to qa, and then create a PR and automatically merge to main.
* After merging to main.
    * Create a tag with the same version as the application version.  
    * Create a release with all the commit messages since the last tag for the description as bullet points.  Put a link to the QA test results in the description.  Handle that this might be the first release.
        
## Dependabot
Setup this workflow.
* Configure Dependabot to check dependencies daily and GitHub Actions dependencies weekly.