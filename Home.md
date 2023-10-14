# GitHub Best Practices

Welcome to the AIFS GitHub Best Practices guide! This document outlines key practices and guidelines for using GitHub effectively within our projects. Following these practices will help us maintain consistency, streamline collaboration, and enhance the quality of our code.

## Table of Contents

1. [Repository Setup](#1-repository-setup)
2. [Collaboration](#2-collaboration)
3. [Integration and Deployment](#3-integration-and-deployment)
4. [Issue Tracking](#4-issue-tracking)
5. [Documentation](#5-documentation)
6. [Security](#6-security)
7. [Peer Reviews](#7-peer-reviews)
8. [Resources](#8-resources)

## 1. Repository Setup

- **Name:** Use the standard [naming conventions](https://github.com/AI-Institute-Food-Systems/aifs-github-best-practices/blob/main/naming_conventions.md) to create a clear and meaningful repository name.
- **Description:** Use the standard [description conventions](https://github.com/AI-Institute-Food-Systems/aifs-github-best-practices/blob/main/description_conventions.md) to create a clear and meaningful repository description.
- **Visibility:** Select between a public or private repository.
- **README:** Include a comprehensive README file with project information and usage instructions.
- **.gitignore:** Use .gitignore for project files that should not be included in the repository. GitHub provides templates to choose from when creating a repository. [Here](https://github.com/AI-Institute-Food-Systems/aifs-github-best-practices/blob/main/.gitignore) is an example of a .gitignore for Python projects.
- **license:** Always include an appropriate license to share your project. Github has the option to choose from various licenses when creating a repository. [Here](https://github.com/AI-Institute-Food-Systems/aifs-github-best-practices/blob/main/LICENSE) is an example of the Apache License 2.0.
- **Branching:** Establish a branching strategy (e.g., feature branches, main/master).
- **Project Structure:** Maintain a well-organized project structure.

## 2. Collaboration

- **Collaborators:** Add team members as collaborators with appropriate permissions.
- **Branch Protections:** Implement branch protections to prevent direct pushes to protected branches.
- **Pull Requests:** Encourage the use of pull requests (PRs) for code changes.
- **Code of Conduct:** Promote a welcoming and inclusive environment by adopting a code of conduct.

## 3. Integration and Deployment

- **Location:** The project repository does not need to be created in the AIFS GitHub. It can be created in your personal team GitHub, but AIFS should still have access to the repository.
- **Files:** Any files mentioned in the documentation (or other parts of the repository) must be included in the repository. In the case of an external file, a link must be provided to that source.
- **Tests:** Include automated tests for code changes.
- **Deployment:** Automate deployment processes code setup and running.

## 4. Issue Tracking

- **Issue Templates:** Use issue templates to standardize issue creation.
- **Labels:** Apply labels for categorizing and prioritizing issues.
- **Assignment:** Assign issues to team members for ownership.

## 5. Documentation

- **README:** Keep the README up to date with project information. Use this [README](https://github.com/AI-Institute-Food-Systems/aifs-github-best-practices/blob/main/README.md) as a template when creating your own. Please follow the format of the README provided.
- **Inline Comments:** All code should include inline code comments for clarity.

### Optional
- You can create separate files for the various sections (Authors, Contact, Acknowledgements, etc.) of the README. If you do so, please include the link to the file in its corresponding section of the README.

## 6. Security

- **Access Control:** Manage access control to protect sensitive information.
- **Dependency Scanning:** Regularly scan for vulnerabilities in dependencies.
- **Security Policies:** Define and enforce security policies.

## 7. Peer Reviews

- **Reviewers:** Each project will be assigned another AIFS team to review the repository (Cross peer-review).
- **Clear Guidelines:** The peer-reviews are to ensure the repository adheres to specifications (e.g. code runs correctly, documentation is present, etc.). A checklist will be provided for the peer review.
- **Feedback:** Provide constructive and respectful feedback during code reviews.
- **Approval Process:** The AIFS dev-team will be responsible for the final repository review before it is linked on the AIFS webpage.

## 8. Resources

- **FoodAtlas:** https://github.com/IBPA/FoodAtlas
- **Google:** https://github.com/google/jax
- **Apple:** https://github.com/apple/foundationdb

## Conclusion

By following these GitHub best practices, we aim to create a collaborative and efficient development environment. Remember that best practices may evolve, so we should continuously review and adapt our processes to improve our projects.

Feel free to contact the AIFS dev-team with any questions or comments.

[Back to the Wiki Home](../wiki)