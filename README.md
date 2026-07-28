# order-service

A Java-based microservice for managing orders, owned by the s2-team at sonusainiopsera. This repository represents one full API application — not modular or split across multiple repos.

## Description

This service was scaffolded as a microservice using a standard Java template. The repository is structured to support a single, self-contained API application with dedicated `main`, `dev`, `QA`, and `prod` branches, along with branch protection rules and required status checks applied automatically at creation time.

## Tech Stack

- **Language:** Java
- **Framework:** Standard (see `pom.xml` or `build.gradle` for dependencies)
- **Template Type:** Microservice

## Quick Start

### Prerequisites

- Java Development Kit (JDK) 11 or higher
- Maven or Gradle (depending on project build tool)

### Clone the Repository

bash
git clone https://github.com/sonusainiopsera/order-service.git
cd order-service


### Install Dependencies

If using Maven:
bash
mvn install


If using Gradle:
bash
./gradlew build


### Run the Service

If using Maven:
bash
mvn spring-boot:run


If using Gradle:
bash
./gradlew bootRun


> TODO: Update run instructions based on the actual entry point and build tool used in this project.

## Project Structure


order-service/
├── src/
│   ├── main/
│   │   ├── java/          # Application source code
│   │   └── resources/     # Configuration files
│   └── test/
│       └── java/          # Test source code
├── pom.xml                # Maven build file (if applicable)
├── build.gradle           # Gradle build file (if applicable)
└── README.md


## Branch Strategy

This repository maintains the following long-lived branches, each with branch protection rules and required status checks enforced:

| Branch | Purpose              |
|--------|----------------------|
| `main` | Stable baseline      |
| `prod` | Production releases  |
| `dev`  | Active development   |
| `QA`   | Quality assurance    |

All branches were configured automatically at repository creation. Do not delete these branches.

## CI/CD

No CI/CD pipeline is currently configured for this repository.

> TODO: Add pipeline configuration (e.g., GitHub Actions, Jenkins, or another CI/CD tool) as needed.

## Contributing

- Branch off from `dev` for new features or bug fixes.
- Use the naming convention: `feature/<short-description>`, `bugfix/<short-description>`, or `hotfix/<short-description>`.
- Open a Pull Request targeting the appropriate branch (`dev`, `QA`, or `prod`).
- Ensure all required status checks pass before requesting a review.
- At least one team member from **s2-team** must approve the PR before merging.

## License

This project is licensed under the [MIT License](LICENSE).
