# Contributing to [PROJECT_NAME]

First off, thank you for considering contributing to [PROJECT_NAME]. It's people like you that make [PROJECT_NAME] such a great tool.

Following these guidelines helps to communicate that you respect the time of the developers managing and developing this open source project. In return, they should reciprocate that respect in addressing your issue, assessing changes, and helping you finalize your pull requests.

## Code of Conduct

This project and everyone participating in it is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [INSERT CONTACT EMAIL].

## Getting Started

Contributions are made to this repo via Issues and Pull Requests (PRs). A few general guidelines that cover both:

- Search for existing Issues and PRs before creating your own.
- We work hard to makes sure issues are handled in a timely manner but, depending on the impact, it could take a while to investigate the root cause. A friendly ping in the comment thread to the submitter or a contributor can help draw attention if your issue is blocking.

### Setting Up Your Development Environment

1.  **Fork the repository** to your own GitHub account.
2.  **Clone the project** to your local machine:
    ```bash
    git clone https://github.com/[YOUR_USERNAME]/[PROJECT_NAME].git
    cd [PROJECT_NAME]
    ```

### Install dependencies:

bash`npm install # or yarn install
Create a branch for your work. We recommend using a descriptive name like feature/add-awesome-thing or fix/issue-123:`
bash
git checkout -b feature/your-feature-name
Make your changes. Please ensure your code follows the project's style guidelines (linters will help you with this).

Write or adapt tests as necessary.

Run the tests to ensure everything is passing:

bash
npm test
npm run test:integration # if applicable
Run the linter to check your code style:

bash
npm run lint
npm run format # to automatically fix formatting issues
Update the documentation if you've changed APIs or added features.

Update the CHANGELOG.md. See the section below for details.

Commit Message Guidelines
We follow the Conventional Commits specification. This leads to more readable messages that are easy to follow when looking through the project history and also allows us to automatically generate the changelog and determine the next semantic version number.

Please use the following format for your commit messages:

text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
Types:

feat: A new feature (correlates with MINOR in Semantic Versioning).

fix: A bug fix (correlates with PATCH in Semantic Versioning).

docs: Documentation only changes.

style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc).

refactor: A code change that neither fixes a bug nor adds a feature.

perf: A code change that improves performance.

test: Adding missing tests or correcting existing tests.

chore: Changes to the build process or auxiliary tools and libraries such as documentation generation.

ci: Changes to our CI configuration files and scripts.

BREAKING CHANGE: a commit that has a footer BREAKING CHANGE: or appends a ! after the type/scope, introduces a breaking API change (correlates with MAJOR in Semantic Versioning).

Examples:

text
feat: add ability to disable telemetry
fix(api): handle empty array in response
docs: update installation instructions
refactor!: remove deprecated config option
Pull Request Process
Ensure your code adheres to the existing style (linters will check this).

Ensure that your changes pass the existing test suite.

Update the README.md and CHANGELOG.md with details of changes, if applicable.

Make sure your branch is up to date with the main branch:

bash
git fetch upstream
git rebase upstream/main
Push your branch to your fork:

bash
git push origin feature/your-feature-name
Open a Pull Request against the main branch of the original repository.

Fill out the Pull Request template completely.

The maintainers will review your PR. They may suggest changes. Once all checks pass and the maintainers approve, your PR will be merged.

Important: All contributors must sign the Contributor License Agreement (CLA) before their pull request can be merged. A bot will guide you through this process on your first pull request.

Reporting a Bug
Ensure the bug was not already reported by searching on GitHub under Issues.

If you're unable to find an open issue addressing the problem, open a new one. Be sure to include a title and clear description, as much relevant information as possible, and a code sample or an executable test case demonstrating the expected behavior that is not occurring.

Suggesting a Feature
Open a new feature request.

Provide a clear and detailed explanation of the feature you want and why it's important.

If you're intending to implement the feature yourself, mention that in the issue.

License
By contributing, you agree that your contributions will be licensed under the GNU General Public License v3.0.
