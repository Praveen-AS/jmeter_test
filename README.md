# jmeter_test

A lightweight Apache JMeter performance test project for checking the availability and response status of a public HTTP endpoint.

## Architecture

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/praveen-as/jmeter_test?utm_source=readme&utm_medium=badge)

## What this project tests

- Sends an HTTPS `GET` request to `https://octopus.energy/order/solar/`
- Runs 5 virtual users
- Uses a 5-second ramp-up period
- Executes 1 iteration per user
- Validates that the response status code is `200`
- Saves raw results and generates an HTML dashboard

The test plan is stored in [QA_HTTP_Request.jmx](QA_HTTP_Request.jmx).

## Tech stack

- **Apache JMeter 5.6.3** - Performance test execution and HTML reporting
- **Java 17** - Required runtime for JMeter
- **GitHub Actions** - Automated test execution on pull requests and manual workflow runs
- **Python 3** - Used in CI to check JMeter results for failed requests
- **JMeter XML (`.jmx`)** - Test plan format
- **JMeter test result (`.jtl`)** - Raw test output
- **HTTPS** - Protocol used by the test request

## Prerequisites

Install and configure the following before running the tests locally:

- Apache JMeter 5.6.3
- Java 17 or later
- The `JMETER_HOME` environment variable pointing to the JMeter installation directory
- Network access to `https://octopus.energy`

Verify the setup:

```text
java -version
jmeter -v
```

## Run locally

From the repository root, run JMeter in non-GUI mode:

```powershell
jmeter -n -t QA_HTTP_Request.jmx -l results.jtl -e -o report
```

To open JMeter's graphical test-plan editor:

```powershell
jmeter -t QA_HTTP_Request.jmx
```

You can also run the test with the JMeter executable from a specific installation:

```powershell
& "$env:JMETER_HOME\bin\jmeter.bat" -n -t "$PWD\QA_HTTP_Request.jmx" -l "$PWD\results.jtl" -e -o "$PWD\report"
```

> The `report` directory must not already exist. Remove the previous report directory before rerunning the test if it is still present.

### Linux or macOS

```bash
jmeter -n -t QA_HTTP_Request.jmx -l results.jtl -e -o report
```

## Results

After a local run:

- `results.jtl` contains the raw sample results
- `report/` contains the generated HTML dashboard
- `jmeter.log` contains JMeter runtime logs

Open `report/index.html` in a browser to view the HTML report.

These generated files and directories are excluded by `.gitignore`:

- `jmeter.log`
- `results.jtl`
- `report/`

## GitHub Actions

The workflow in [.github/workflows/jmeter.yml](.github/workflows/jmeter.yml):

- Runs for pull requests targeting `main`
- Can be started manually with **Actions > JMeter tests > Run workflow**
- Uses Ubuntu
- Installs Java 17 and JMeter 5.6.3
- Runs the test in non-GUI mode
- Checks `results.jtl` and fails the workflow if any sample or assertion fails
- Uploads the HTML report as a `jmeter-report` artifact
