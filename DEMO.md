# ThreatSentry CLI - Project Demo

Author: Solomon Frazier
Course: IS2083 Advanced Scripting

## Setup

- Ubuntu running through WSL2
- Python virtual environment
- UTSA VPN connected
- Qwen Coder API configured through environment variables

## Command-Line Interface

python logtriage.py --help

## Live Execution

Model: qwen3-coder-next
Dataset: Local Linux authentication log

Total entries assessed: 148
BENIGN: 135
SUSPICIOUS: 11
MALICIOUS: 2

## Generated Outputs

- results.csv
- results.json
- rule.txt

## Detection Rule Validation

The original AI-generated Sigma rule contained an
unsupported aggregation condition. The condition was
simplified and the file was renamed to
linux_privilege_escalation.yml.

Final validation:
- 0 rule errors
- 0 condition errors
- 0 validation issues

Detection accuracy requires further testing.

## Testing and Security Analysis

- Pytest: 5 tests passed
- Semgrep: 151 rules executed, 0 findings
- GitHub Actions: Successful

## Security and Privacy

API credentials, authentication logs, and private
assessment results are excluded from the public repository.

## Future Improvements

Improve detection accuracy, validate generated rules
automatically, and reduce false positives.

## Demo Evidence

![Validation results](screenshots/demo_validation.png)

## Full Demo Walkthrough

### 1. Command-Line Interface
![CLI options](screenshots/01_cli.png)

### 2. Live Log Assessment
![Live execution](screenshots/02_live_run.png)

### 3. Generated Detection Rule
![Sigma rule](screenshots/03_rule.png)

### 4. Unit Testing
![Pytest results](screenshots/04_pytest.png)

### 5. Static Security Analysis
![Semgrep results](screenshots/05_semgrep.png)
