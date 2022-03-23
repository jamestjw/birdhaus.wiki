Our CI/CD pipeline runs on [**CircleCI**](https://circleci.com). The configuration file can be found at `.circleci/config.yml`.

# Workflows
* [checks](#checks)
  * [static-code-analysis](#static-code-analysis)
  * [run-test-suite](#run-test-suite)
* [build_and_deploy](#build_and_deploy)
  * [build](#build)
  * [publish-github-release](#publish-github-release)

## checks
### static-code-analysis
This step of the workflow runs static code analysis to catch potential errors in the program before compiling it. The [checkstyle](https://checkstyle.sourceforge.io) linter is used to enforce coding standards. We make use of `gradle` to execute the linting, i.e. by executing the command `gradle check`.

### run-test-suite
This step of the workflow runs the entire test suite of the application. For unit tests, we make use of **JUnit Jupiter** (part of [JUnit5](https://junit.org/junit5/docs/current/user-guide/#overview-what-is-junit-5)). We once again leverage `gradle` to execute these tests by executing the command `gradle test`. At the beginning and end of this step, a notification is sent to the Discord server of the development team to facilitate the tracking of the results of these tests.

## build_and_deploy
This workflow is only executed when a new release is created. The main objective is to deploy the mod. Here, the `build` job is ran first before the `publish-github-release` job.
### build
Builds the project to produce a JAR file, this JAR file is then saved to be used in the `publish-github-release` job. In this step, we also save the tag number of the release to be used in future deployment jobs.

### publish-github-release
Loads the JAR file produced by the `build` step. Adds the file as an artefact in the Github release based on the tag number.