# Splunk SIEM Home Lab

## Project Overview

This project demonstrates the deployment and configuration of a Splunk Enterprise SIEM environment to investigate suspicious authentication activity, detect potential brute-force attacks, and visualize security events.

## Tools and Technologies

- Splunk Enterprise
- Ubuntu Server 24.04 LTS
- Oracle VirtualBox
- Windows 11
- Search Processing Language (SPL)
- CSV security logs
- SHA-256 and SHA-512 integrity verification

## Lab Environment

- Virtual machine: Splunk-SIEM-Lab
- Memory: 4 GB
- Processors: 2
- Virtual storage: 50 GB
- Network: NAT with port forwarding
- Splunk web interface: TCP port 8000
- Security index: security_lab
- Source type: lab_auth_csv

## Installation and Configuration

1. Verified the Ubuntu installation image using SHA-256.
2. Configured an Ubuntu Server virtual machine.
3. Verified the Splunk installation package using SHA-512.
4. Installed and started Splunk Enterprise.
5. Configured port forwarding to access Splunk Web.
6. Created a custom security index and source type.
7. Imported eight simulated authentication events.

## Security Investigation

### Failed Login Detection

```spl
index=security_lab action=failure
```

Identified five failed authentication attempts.

### Suspicious IP Address Analysis

```spl
index=security_lab action=failure
| stats count AS failed_attempts BY src_ip username
| sort - failed_attempts
```

Identified repeated failed login attempts from the same source IP address against the admin account.

### Potential Account Compromise

```spl
index=security_lab src_ip="198.51.100.25" username="admin"
| sort 0 _time
| table _time username src_ip action
```

Identified five failed login attempts followed by a successful login from the same IP address.

## Investigation Findings

| Indicator | Finding |
|---|---|
| Source IP | 198.51.100.25 |
| Targeted account | admin |
| Failed attempts | 5 |
| Subsequent successful login | 1 |
| Activity duration | 25 seconds |
| Potential attack | Brute-force attack |
| Potential impact | Account compromise |

The authentication pattern suggests a potential account
compromise but does not independently confirm unauthorized access.

## Recommended Incident Response

- Investigate the source IP address.
- Verify the successful login with the account owner.
- Review additional authentication and activity logs.
- Escalate suspicious activity to the security team.
- Reset compromised credentials if warranted.
- Review multifactor authentication controls.

## Security Monitoring Dashboard

Created a Splunk dashboard containing:

- Authentication Activity column chart
- Successful and failed login statistics
- Suspicious Login Activity table
- Source IP and username analysis

## Troubleshooting

During initial data ingestion, searches returned zero events.
I checked the index, expanded the search time range, and
retried the upload using the configured source type and index.
I then verified that all eight events were successfully indexed.

## Skills Demonstrated

- SIEM deployment and configuration
- Linux administration
- Virtual machine configuration
- File integrity verification
- Security log ingestion
- SPL querying
- Authentication monitoring
- Brute-force detection
- Security event investigation
- Dashboard creation
- Technical documentation

## Disclaimer

This project uses AI-generated synthetic authentication logs
and documentation IP addresses for educational purposes.
No real systems or accounts were attacked or compromised.

## Author

Grant Tuleya
CompTIA A+ | Network+ | Security+
