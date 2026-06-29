# Salesforce Scale Test - CRUD Load Generation Script

A ready-to-use Apache JMeter test plan for load testing Salesforce CRUD operations via the REST API. Designed for use with Salesforce Scale Test to validate application performance before peak demand.

## What This Test Does

This JMeter test plan executes a full CRUD lifecycle against three Salesforce objects:

| Step | Operation | Object | Description |
|------|-----------|--------|-------------|
| 1 | **Create** | Account | Creates an Account with data from CSV |
| 2 | **Read** | Account | Reads back the created Account |
| 3 | **Create** | Contact | Creates a Contact linked to the Account |
| 4 | **Read** | Contact | Reads back the created Contact |
| 5 | **Create** | Case | Creates a Case linked to Account & Contact |
| 6 | **Read** | Case | Reads back the created Case |
| 7 | **Update** | Account | Updates Description and NumberOfEmployees |
| 8 | **Update** | Case | Updates Status to "Working" and Priority |
| 9 | **Delete** | Case | Deletes the test-created Case |
| 10 | **Delete** | Contact | Deletes the test-created Contact |
| 11 | **Delete** | Account | Deletes the test-created Account |

### Delete Safety

**DELETE operations ONLY target records created during the test run.** Record IDs are captured from CREATE responses via JSON Extractors and are guarded by If Controllers that skip deletes if the corresponding create failed. Pre-existing org data is never deleted.

## Prerequisites

- **Apache JMeter 5.x+** — [Download here](https://jmeter.apache.org/download_jmeter.cgi)
- **Java 8+** — Required by JMeter
- **Salesforce Access Token** — OAuth Bearer token with API access

## Getting a Salesforce Access Token

### Option 1: Connected App (Recommended for Scale Test)

1. In Salesforce Setup, create a Connected App with OAuth enabled
2. Select "Full access" or appropriate scopes (`api`, `refresh_token`)
3. Use the OAuth 2.0 Username-Password flow or Web Server flow to obtain a token
4. The access token will be passed to JMeter at runtime

### Option 2: Salesforce CLI

```bash
sf org display --target-org <your-org-alias> --verbose
```

Copy the `Access Token` value from the output.

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/<your-org>/salesforce-scale-test.git
cd salesforce-scale-test
```

### 2. Run in CLI Mode (Non-GUI)

```bash
jmeter -n \
  -t test-plans/salesforce-crud-load-test.jmx \
  -JaccessToken=<YOUR_ACCESS_TOKEN> \
  -l results/test-results.jtl \
  -e -o results/html-report
```

### 3. Run in GUI Mode (For Debugging)

```bash
jmeter -t test-plans/salesforce-crud-load-test.jmx
```

Then set the `ACCESS_TOKEN` variable in JMeter's User Defined Variables before running.

## Configuration

### Command Line Properties

Override any setting via `-J<property>=<value>`:

| Property | Default | Description |
|----------|---------|-------------|
| `accessToken` | *(required)* | Salesforce OAuth Bearer token |
| `sfInstance` | `stsdemo.my.salesforce.com` | Salesforce instance URL |
| `apiVersion` | `v67.0` | REST API version |
| `threadCount` | `10` | Number of concurrent virtual users |
| `rampUpSeconds` | `30` | Time to ramp up all threads |
| `loopCount` | `5` | Iterations per thread |
| `thinkTimeMs` | `2000` | Pause between requests (ms) |

### Example: Custom Configuration

```bash
# 50 users, 60-second ramp-up, 10 iterations per user, targeting a different org
jmeter -n \
  -t test-plans/salesforce-crud-load-test.jmx \
  -JaccessToken=<TOKEN> \
  -JsfInstance=myorg.my.salesforce.com \
  -JthreadCount=50 \
  -JrampUpSeconds=60 \
  -JloopCount=10 \
  -l results/test-results.jtl
```

### Calculating Target RPS

Use Little's Law to determine thread count:

```
threads = target_RPS × average_response_time_seconds
```

For example, to achieve 100 RPS with 0.5s average response time:
```
threads = 100 × 0.5 = 50 threads
```

## Test Data

CSV files in `test-data/` provide parameterized values for record creation:

- **accounts.csv** — 50 rows of Account data (Name, Phone, Industry, etc.)
- **contacts.csv** — 50 rows of Contact data (FirstName, LastName, Email, etc.)
- **cases.csv** — 50 rows of Case data (Subject, Priority, Origin, etc.)

Each thread reads from these CSVs independently, and records are tagged with thread/iteration numbers to ensure uniqueness.

## Viewing Results

### HTML Report (Recommended)

```bash
jmeter -g results/test-results.jtl -o results/html-report
```

Open `results/html-report/index.html` in a browser.

### Key Metrics to Monitor

- **Throughput** — Requests per second achieved
- **Response Time (90th/95th percentile)** — Latency under load
- **Error Rate** — Percentage of failed requests
- **Transaction Times** — End-to-end time for each CRUD operation

## Scale Test Integration

To use this script with Salesforce Scale Test:

1. **Plan** — Use Scale Test's Test Plan Creation to identify peak hour data
2. **Schedule** — Book a slot in the Test Scheduler (minimum 2 weeks advance notice)
3. **Configure** — Set `threadCount` and `loopCount` to match your target RPS
4. **Execute** — Run the JMeter script during the booked Scale Test window
5. **Analyze** — Use Scale Center to review performance metrics

### Important Notes

- Always get formal Salesforce approval before running load tests
- Scale Test requires a Hyperforce Full Copy Sandbox
- Start with low thread counts and gradually increase
- Use Trial Accuracy to validate test workload matches production patterns

## Repository Structure

```
salesforce-scale-test/
├── README.md                              # This file
├── test-plans/
│   └── salesforce-crud-load-test.jmx      # JMeter test plan
├── test-data/
│   ├── accounts.csv                       # Account test data (50 rows)
│   ├── contacts.csv                       # Contact test data (50 rows)
│   └── cases.csv                          # Case test data (50 rows)
└── config/
    └── test.properties                    # Configuration reference
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `401 Unauthorized` | Access token expired — generate a new one |
| `403 Forbidden` | User lacks API access — check profile permissions |
| `INVALID_SESSION_ID` | Token is invalid — re-authenticate |
| `REQUEST_LIMIT_EXCEEDED` | Too many API calls — reduce thread count or add think time |
| `UNABLE_TO_LOCK_ROW` | Row lock contention — ensure CSV data varies record IDs |
| Low throughput | Increase thread count; check think time isn't too high |
| DELETE failures | Expected if CREATE failed — check If Controller guards |
