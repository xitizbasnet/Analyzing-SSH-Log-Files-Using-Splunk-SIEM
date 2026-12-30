
# 🔐 Analyzing SSH Log Files Using Splunk SIEM

![SIEM](https://img.shields.io/badge/Focus-SIEM%20Analysis-blue)
![Splunk](https://img.shields.io/badge/Tool-Splunk%20Enterprise-black)
![Security](https://img.shields.io/badge/Domain-Server%20Security-red)
![Level](https://img.shields.io/badge/Level-Beginner-green)

## 📌 Introduction

Secure Shell (SSH) is a network protocol used to establish secure remote connections between computers and servers. System administrators and security professionals commonly use SSH to manage Linux servers, configure systems, transfer files, and perform remote administration.

SSH logs provide valuable visibility into remote access activity, including:

- SSH connection attempts.
- Source and destination IP addresses.
- Authentication success or failure.
- Connection timestamps.
- SSH protocol versions.
- Encryption algorithms and key-exchange information.
- Client and server identification.
- Remote access activity recorded by the operating system.

Analyzing SSH logs using **Splunk SIEM** enables security professionals to monitor remote access, identify suspicious login patterns, investigate unauthorized access attempts, and detect potential security threats.

In this project, we will upload a sample SSH log dataset into Splunk, inspect its structure, perform searches using Splunk Search Processing Language (SPL), and investigate potentially suspicious SSH activity.

> [!IMPORTANT]
> SSH protocol logs and operating-system authentication logs are not the same. The SecRepo sample used in this project is a network-monitoring dataset. It may provide SSH connection and protocol metadata without containing usernames, individual authentication failures, or commands executed inside SSH sessions. We will analyze the fields actually available in the dataset.

---

## 🎯 Project Objectives

By completing this project, you will learn how to:

- Understand SSH logs and their structure.
- Download and prepare a sample SSH log dataset.
- Upload SSH logs into Splunk SIEM.
- Configure indexes and sourcetypes.
- Search and inspect SSH events using SPL.
- Identify important SSH log fields.
- Analyze SSH connection activity.
- Identify frequently communicating SSH clients and servers.
- Investigate SSH authentication results when available.
- Analyze SSH protocol versions and encryption algorithms.
- Identify unusual connection patterns.
- Investigate potentially suspicious source IP addresses.
- Understand the limitations of network-based SSH monitoring.
- Prepare a basic SSH security analysis report.

---

## 🧰 Tools and Technologies

| Tool | Purpose |
|---|---|
| **Splunk Enterprise** | Log ingestion, searching, and security analysis |
| **Splunk Search & Reporting** | Running SPL queries and analyzing events |
| **SecRepo SSH Dataset** | Historical SSH sample data |
| **Web Browser** | Downloading the sample dataset |
| **VirusTotal** | Optional IP reputation research |
| **MITRE ATT&CK** | Understanding relevant adversary techniques |

---

## 📋 Prerequisites

Before starting, ensure that you have:

- A working Splunk Enterprise instance.
- Access to the Splunk Web interface.
- Basic familiarity with Splunk navigation.
- A sample SSH log file downloaded to your computer.
- Basic understanding of SSH remote access and authentication.

### Sample SSH Dataset

For this exercise, use the SSH log dataset provided by SecRepo.

🔗 **Download SSH Dataset:** https://www.secrepo.com/maccdc2012/ssh.log.gz

The dataset is part of the historical MACCDC2012 network traffic collection.

> [!NOTE]
> The dataset contains historical SSH-related network observations. It should not be assumed to contain all the information available in Linux `/var/log/auth.log` or systemd journal authentication records.

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["Download Sample SSH Logs"] --> B["Extract and Inspect Log File"]
    B --> C["Open Splunk Web"]
    C --> D["Upload SSH Dataset"]
    D --> E["Configure Index and Sourcetype"]
    E --> F["Verify Indexed Events"]
    F --> G["Inspect SSH Log Fields"]
    G --> H["Extract Relevant Fields"]
    H --> I["Analyze SSH Connections"]
    I --> J["Investigate Authentication Metadata"]
    J --> K["Analyze SSH Protocol Details"]
    K --> L["Identify Unusual Activity"]
    L --> M["Prepare Security Report"]
```

---

# 🛠️ Practical Implementation

## Step 1: Download the Sample SSH Log File

Download the sample SSH log file from SecRepo:

🔗 https://www.secrepo.com/maccdc2012/ssh.log.gz

Save the downloaded file in a location accessible from your computer.

The downloaded file uses GZIP compression.

If necessary, extract it using an archive utility such as 7-Zip or an appropriate GZIP utility.

After extraction, open the resulting file using a text editor.

### Understand the SSH Log Structure

SSH logs can contain different information depending on where they originate.

For example, network-monitoring tools such as Zeek can record SSH connection and protocol metadata.

| Field | Description |
|---|---|
| Timestamp | Time when the SSH event was observed |
| Connection ID | Identifier associated with the network connection |
| Source IP | IP address of the SSH client |
| Source Port | Client-side port |
| Destination IP | IP address of the SSH server |
| Destination Port | Server-side port |
| SSH Version | SSH protocol version |
| Authentication Success | Authentication result, if observed and available |
| Client Software | SSH client identification string |
| Server Software | SSH server identification string |
| Encryption Algorithm | Negotiated encryption algorithm |
| MAC Algorithm | Message authentication algorithm |
| Key Exchange Algorithm | Negotiated key-exchange algorithm |
| Host Key Algorithm | SSH host-key algorithm |

### Common SSH Concepts

| Concept | Description |
|---|---|
| SSH Client | Device initiating the SSH connection |
| SSH Server | Device accepting SSH connections |
| Authentication | Process used to verify a user's identity |
| Password Authentication | Authentication using a password |
| Public Key Authentication | Authentication using a private/public key pair |
| SSH Protocol Version | Version of the SSH protocol |
| Key Exchange | Process used to establish shared cryptographic secrets |
| Host Key | Key used to identify the SSH server |

> [!IMPORTANT]
> A network SSH log may record the connection and negotiated cryptographic algorithms without revealing the authenticated username or the commands executed during the session.

---

## Step 2: Upload SSH Logs to Splunk

1. Open your Splunk Web interface.
2. Log in using your Splunk credentials.
3. Navigate to **Add Data**.
4. Select **Upload**.
5. Click **Select File**.
6. Browse to the extracted SSH log file.
7. Select the file and proceed.

Splunk provides an upload workflow for ingesting local log files.

---

## Step 3: Configure the Source Type and Index

After selecting the file, review the data preview and input settings.

For this exercise, use the following example configuration:

| Setting | Example | Description |
|---|---|---|
| Host | `ssh-lab` | Identifies the logical source host |
| Source Type | `maccdc_ssh` | Custom label for this SSH dataset |
| Index | `ssh_lab` | Dedicated index for SSH analysis |

These are example names. Use the same values consistently in your SPL searches.

### Review the Log Format

Before submitting the file, check:

- Are events separated by individual lines?
- Does the file contain a `#fields` header?
- Are fields separated by tabs?
- Are timestamps recognized correctly?
- Are IP addresses and ports extracted correctly?
- Are connection identifiers preserved?

The SecRepo SSH dataset may use Zeek/Bro-style tab-separated records. If so, inspect its `#fields` header and configure field extraction based on the actual field order and delimiters.

Do not assume that selecting `syslog` automatically extracts fields from a Zeek/Bro-style SSH log.

After reviewing the settings:

1. Confirm event-breaking configuration.
2. Verify timestamp recognition.
3. Select the intended index.
4. Review the sourcetype.
5. Click **Submit**.

---

## Step 4: Verify the SSH Log Upload

After uploading the dataset, navigate to **Search & Reporting**.

Run the following search:

```spl
index=ssh_lab sourcetype=maccdc_ssh
```

To display the first 20 events:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| head 20
```

To calculate the total number of indexed SSH events:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS total_ssh_events
```

### What to verify

- Events are successfully indexed.
- Individual SSH records are displayed correctly.
- Timestamps are recognized.
- Raw event data is readable.
- The selected index and sourcetype are correct.

> [!WARNING]
> If no events appear, verify the index, sourcetype, time range, and upload status. Incorrect event-breaking or timestamp settings can also affect search results.

---

# 🔍 SSH Log Analysis Using SPL

The following searches assume that the relevant SSH fields have been extracted successfully.

The examples use common Zeek/Bro-style field names:

| Field | Meaning |
|---|---|
| `id.orig_h` | Source/client IP address |
| `id.orig_p` | Source/client port |
| `id.resp_h` | Destination/server IP address |
| `id.resp_p` | Destination/server port |
| `version` | SSH protocol version |
| `auth_success` | Authentication success indicator, when recorded |
| `client` | SSH client software identification |
| `server` | SSH server software identification |
| `cipher_alg` | Negotiated encryption algorithm |
| `mac_alg` | Negotiated message authentication algorithm |
| `kex_alg` | Negotiated key-exchange algorithm |
| `host_key_alg` | Host-key algorithm |

Your dataset may use different field names. Confirm the actual fields before running the searches.

## Step 5: Inspect Available SSH Fields

Start by examining a sample of indexed events.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| head 20
```

Review the extracted fields and raw event content.

To identify available fields:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| fieldsummary
```

If fields are not extracted automatically, configure field extraction based on the actual log structure.

### Example: Extract Fields Using rex

The following example illustrates how to extract an IP address from a raw event containing a `source_ip=` value.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| rex field=_raw "source_ip=(?<source_ip>\d{1,3}(?:\.\d{1,3}){3})"
| table _time source_ip _raw
```

This is only an example. The regular expression must match the actual structure of your log records.

For Zeek/Bro-style tab-separated logs, delimiter-based extraction using the `#fields` header and actual field order is generally more reliable than applying unrelated regular expressions.

---

## Step 6: Search for SSH Events

Retrieve all events from the uploaded SSH dataset.

```spl
index=ssh_lab sourcetype=maccdc_ssh
```

To display selected fields:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| table _time id.orig_h id.resp_h id.resp_p version client server
```

### What to investigate

- Which devices are initiating SSH connections?
- Which servers are receiving SSH connections?
- Are connections using the expected SSH protocol version?
- Which SSH clients are being observed?
- Are there unexpected source or destination IP addresses?

---

## Step 7: Identify the Most Active SSH Clients

Determine which client IP addresses generate the highest number of SSH events.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS total_connections BY id.orig_h
| sort - total_connections
| head 20
```

### Security relevance

Investigate:

- Clients generating unusually high SSH activity.
- Unknown devices connecting to SSH servers.
- Unexpected remote administration activity.
- Repeated connection attempts from unfamiliar addresses.

A high connection count alone does not prove malicious activity. Compare the results with expected network behavior.

---

## Step 8: Identify the Most Frequently Accessed SSH Servers

Determine which SSH servers receive the highest number of observed connections.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS total_connections BY id.resp_h
| sort - total_connections
| head 20
```

### Security relevance

Investigate:

- Servers receiving unexpected SSH connections.
- Servers exposed to more clients than expected.
- Unusual connection activity involving critical infrastructure.
- Unexpected SSH destinations within the network.

---

## Step 9: Analyze SSH Destination Ports

SSH commonly uses TCP port 22, although administrators can configure alternative ports.

Analyze the destination ports observed in the dataset.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY id.resp_p
| sort - connection_count
```

### Security relevance

Investigate:

- SSH connections using unexpected destination ports.
- SSH services running on non-standard ports.
- Unexpected services receiving SSH-related traffic.

> [!NOTE]
> A non-standard destination port does not automatically indicate malicious activity. Verify the server configuration and expected network architecture.

---

## Step 10: Analyze SSH Protocol Versions

Identify the SSH protocol versions observed in the dataset.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY version
| sort - connection_count
```

### Security relevance

Investigate:

- Unexpected protocol versions.
- Legacy SSH protocol usage.
- Differences between client and server configurations.

Older protocol versions and outdated implementations may introduce security risks.

> [!IMPORTANT]
> SSH protocol version information is not the same as the software version. A server advertising SSH-2.0 may still be running an outdated SSH implementation.

---

## Step 11: Analyze SSH Authentication Results

If the dataset contains an `auth_success` field, analyze the recorded authentication results.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY auth_success
| sort - connection_count
```

To investigate connections where authentication was recorded as unsuccessful:

```spl
index=ssh_lab sourcetype=maccdc_ssh auth_success=false
| table _time id.orig_h id.resp_h auth_success client server
```

To analyze successful authentication observations:

```spl
index=ssh_lab sourcetype=maccdc_ssh auth_success=true
| stats count AS successful_connections BY id.orig_h id.resp_h
| sort - successful_connections
```

### Security relevance

Investigate:

- Repeated unsuccessful authentication observations.
- Unexpected successful authentication activity.
- Unfamiliar clients communicating with critical servers.
- Unusual patterns involving the same source address.

> [!WARNING]
> Zeek SSH protocol metadata may not provide a complete record of individual username/password attempts. For reliable authentication monitoring, use operating-system authentication logs such as Linux `sshd` records from `/var/log/auth.log` or the systemd journal.

---

## Step 12: Analyze SSH Activity Over Time

Analyze SSH event volume in one-hour intervals.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| timechart span=1h count AS ssh_events
```

### Investigate Connection Spikes

Look for:

- Sudden increases in SSH connection activity.
- Unusual connection bursts from one source.
- Unexpected activity outside normal operating hours.
- Significant changes in the number of SSH connections.

To analyze authentication observations over time, if the field is available:

```spl
index=ssh_lab sourcetype=maccdc_ssh auth_success=false
| timechart span=1h count AS unsuccessful_auth_observations
```

> [!TIP]
> Establish a baseline of normal SSH activity before classifying an increase as suspicious. Scheduled administration, automation, and monitoring systems can generate legitimate connection spikes.

---

## Step 13: Analyze SSH Client and Server Software

SSH connections may include client and server software identification strings.

Identify the most frequently observed clients:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY client
| sort - connection_count
| head 20
```

Identify the most frequently observed servers:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY server
| sort - connection_count
| head 20
```

### Security relevance

Investigate:

- Unexpected SSH client implementations.
- Unfamiliar server software identification strings.
- Legacy or outdated software versions.
- Unexpected changes in the software used by clients or servers.

> [!NOTE]
> Software identification strings are supplied during the SSH handshake and can be modified. They should not be treated as definitive proof of the actual installed software version.

---

## Step 14: Analyze SSH Encryption Algorithms

SSH uses cryptographic algorithms to protect communication between clients and servers.

Analyze the encryption algorithms observed in the dataset.

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY cipher_alg
| sort - connection_count
```

Analyze the key-exchange algorithms:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY kex_alg
| sort - connection_count
```

Analyze the message authentication algorithms:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS connection_count BY mac_alg
| sort - connection_count
```

### Security relevance

Investigate:

- Legacy or weak cryptographic algorithms.
- Unexpected algorithm negotiation.
- Differences between approved and observed configurations.
- Servers using algorithms that are no longer permitted by organizational policy.

> [!IMPORTANT]
> Algorithm names should be evaluated against current security guidance and organizational policy. An algorithm appearing in a log does not, by itself, prove that a connection was compromised.

---

## Step 15: Investigate Unusual SSH Source IP Addresses

Investigate SSH activity from a specific source IP address.

Replace the example address with an IP address observed in your dataset.

```spl
index=ssh_lab sourcetype=maccdc_ssh id.orig_h="192.168.1.10"
| table _time id.orig_h id.resp_h id.resp_p version client server
```

To identify source addresses communicating with multiple SSH servers:

```spl
index=ssh_lab sourcetype=maccdc_ssh
| stats count AS total_connections dc(id.resp_h) AS unique_servers BY id.orig_h
| sort - unique_servers
| head 20
```

### Security relevance

Investigate:

- A source connecting to many SSH servers.
- Unexpected remote access from unfamiliar networks.
- Connections involving unusual destination servers.
- Repeated connection activity from the same source.

These patterns may indicate legitimate administration, automated monitoring, network discovery, or unauthorized activity. Additional evidence is required.

---

# 🔎 Additional Analysis: Linux SSH Authentication Logs

The SecRepo SSH dataset is useful for analyzing SSH network and protocol activity. However, if your objective is to investigate actual Linux SSH login attempts, usernames, authentication failures, and successful logins, you should also collect operating-system authentication logs.

On many Ubuntu systems, SSH authentication events are recorded in:

```text
/var/log/auth.log
```

On systems using systemd, SSH service events may also be available through:

```bash
sudo journalctl -u ssh
```

On some Linux distributions, the SSH service unit may be named `sshd` instead.

### Example Linux Authentication Log Events

The following examples are illustrative:

```text
Dec 30 08:15:12 server sshd[1234]: Failed password for invalid user test from 192.168.1.50 port 52341 ssh2

Dec 30 08:16:20 server sshd[1235]: Accepted publickey for admin from 192.168.1.60 port 52342 ssh2

Dec 30 08:17:10 server sshd[1236]: Failed password for admin from 192.168.1.50 port 52343 ssh2
```

These records provide authentication details that are not necessarily available in network-level SSH logs.

> [!WARNING]
> Do not assume that every Linux distribution uses the same log file or service name. Verify the operating system's logging configuration before collecting SSH authentication events.

---

# 📊 Additional SSH Authentication Investigation Queries

The following searches are intended for operating-system SSH authentication logs that have been forwarded to Splunk.

For these examples, assume:

- Index: `linux_auth`
- Sourcetype: `linux_secure`
- SSH authentication events are available in the raw event text.

Your actual index and sourcetype may be different.

## 1. Find Failed SSH Login Attempts

```spl
index=linux_auth sourcetype=linux_secure "Failed password"
| stats count AS failed_attempts BY host
| sort - failed_attempts
```

## 2. Identify Source IPs with Repeated Failed Logins

```spl
index=linux_auth sourcetype=linux_secure "Failed password"
| rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count AS failed_attempts BY src_ip
| sort - failed_attempts
```

## 3. Identify Failed Login Attempts by Username

```spl
index=linux_auth sourcetype=linux_secure "Failed password"
| rex field=_raw "Failed password for (?:invalid user )?(?<user>\S+) from"
| stats count AS failed_attempts BY user
| sort - failed_attempts
```

## 4. Identify Successful SSH Logins

```spl
index=linux_auth sourcetype=linux_secure "Accepted"
| rex field=_raw "Accepted \S+ for (?<user>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| table _time host user src_ip _raw
```

## 5. Identify Multiple Failed Login Attempts Within an Hour

```spl
index=linux_auth sourcetype=linux_secure "Failed password"
| rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| bin _time span=1h
| stats count AS failed_attempts BY _time src_ip
| where failed_attempts > 5
| sort - failed_attempts
```

## 6. Investigate Invalid Username Attempts

```spl
index=linux_auth sourcetype=linux_secure "invalid user"
| rex field=_raw "invalid user (?<user>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count AS attempts BY src_ip user
| sort - attempts
```

> [!NOTE]
> These regular expressions are examples for common OpenSSH log messages. Actual message formats can vary across distributions and SSH versions. Validate the extraction against your own raw authentication events.

---

# 🧪 Practical Exercises

Complete the following exercises to reinforce your understanding.

| Exercise | Task | Expected Learning Outcome |
|---|---|---|
| 1 | Download and upload the SSH dataset | Understand log ingestion |
| 2 | Verify indexed events | Confirm data availability |
| 3 | Inspect available SSH fields | Understand log structure |
| 4 | Identify active SSH clients | Analyze source activity |
| 5 | Identify frequently accessed servers | Understand destination activity |
| 6 | Analyze SSH destination ports | Identify service configurations |
| 7 | Analyze SSH protocol versions | Understand protocol usage |
| 8 | Investigate authentication metadata | Understand available authentication evidence |
| 9 | Analyze SSH client and server software | Review software identification |
| 10 | Analyze SSH cryptographic algorithms | Understand negotiated security parameters |
| 11 | Investigate unusual source IPs | Identify suspicious connection patterns |
| 12 | Analyze Linux SSH authentication logs | Investigate actual login attempts |
| 13 | Prepare an SSH security report | Document investigation findings |

---

# 📝 SSH Security Analysis Report Template

After completing the exercises, document your observations.

## 1. Project Information

| Item | Details |
|---|---|
| Project | SSH Log Analysis Using Splunk SIEM |
| Dataset | MACCDC2012 SSH Logs |
| SIEM Platform | Splunk Enterprise |
| Analysis Type | SSH Remote Access and Security Analysis |
| Analyst | [Your Name] |
| Analysis Date | [Date] |

## 2. Analysis Summary

Describe the SSH dataset, the analysis performed, and the overall observations.

## 3. Key Findings

| Investigation Area | Observation | Status |
|---|---|---|
| SSH Clients | [Document observations] | [Normal / Investigate] |
| SSH Servers | [Document observations] | [Normal / Investigate] |
| Destination Ports | [Document observations] | [Normal / Investigate] |
| Protocol Versions | [Document observations] | [Normal / Investigate] |
| Authentication Metadata | [Document observations] | [Normal / Investigate] |
| SSH Software | [Document observations] | [Normal / Investigate] |
| Encryption Algorithms | [Document observations] | [Normal / Investigate] |
| Unusual Source IPs | [Document observations] | [Unverified / Investigate] |

## 4. Evidence Collection

Include relevant evidence such as:

- Splunk search queries.
- Screenshots of SSH event searches.
- Top SSH client IP addresses.
- Top SSH destination servers.
- SSH protocol version statistics.
- Authentication observations, where available.
- SSH software identification results.
- Cryptographic algorithm statistics.
- Linux authentication log evidence, if collected.

## 5. Conclusion

Summarize the results of the SSH log analysis.

Clearly distinguish between:

- Normal SSH activity.
- Unusual but unconfirmed activity.
- Confirmed security incidents, if supported by sufficient evidence.

---

# 🔐 Security Best Practices

When monitoring SSH activity:

- Disable unnecessary SSH access.
- Prefer public-key authentication where appropriate.
- Disable direct root login when operationally possible.
- Use strong authentication controls.
- Consider multi-factor authentication for remote administration.
- Restrict SSH access to authorized networks and users.
- Monitor repeated authentication failures.
- Investigate unexpected successful logins.
- Review SSH configuration and permitted cryptographic algorithms.
- Keep SSH server software updated.
- Protect authentication logs from unauthorized access or modification.
- Restrict access to Splunk indexes containing sensitive information.
- Correlate SSH activity with firewall, endpoint, and operating-system logs.
- Maintain appropriate log retention policies.

---

# ⚠️ Common Challenges and Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No SSH events returned | Incorrect index or sourcetype | Verify upload settings |
| Events appear as one record | Incorrect event-breaking configuration | Review line-breaking settings |
| Missing SSH fields | Field extraction not configured | Inspect raw events and configure extraction |
| Incorrect timestamps | Timestamp parsing issue | Review timestamp recognition |
| Username field is missing | Network dataset does not contain usernames | Collect operating-system authentication logs |
| Failed login search returns no results | Dataset does not contain individual authentication records | Use Linux SSH authentication logs |
| Command activity is unavailable | SSH network logs do not record commands executed inside sessions | Collect endpoint or Linux audit telemetry |
| Authentication field is missing | Dataset does not contain authentication metadata | Inspect available fields |
| SSH software information is missing | Identification strings are unavailable | Review raw SSH records and dataset schema |

---

# 📚 Key Concepts Learned

After completing this project, you should understand:

- The purpose of SSH logs in remote-access security monitoring.
- How to ingest SSH logs into Splunk SIEM.
- The importance of indexes and sourcetypes.
- How to inspect raw SSH events and extracted fields.
- How to use SPL commands such as `stats`, `sort`, `rex`, `eval`, and `timechart`.
- How to identify active SSH clients and servers.
- How to analyze SSH protocol and cryptographic information.
- The difference between network SSH metadata and operating-system authentication logs.
- How to investigate failed and successful login activity when authentication logs are available.
- How to identify unusual remote-access patterns.
- How to document SSH security findings.

---

# 🔗 Official Documentation and References

| Resource | Description |
|---|---|
| [Splunk Documentation](https://help.splunk.com/) | Official Splunk product documentation |
| [Splunk Upload Data](https://help.splunk.com/en/splunk-enterprise/get-data-in/get-started-with-getting-data-in/10.0/how-to-get-data-into-your-splunk-deployment/upload-data) | Uploading files into Splunk |
| [Splunk rex Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/rex) | Extracting fields using regular expressions |
| [Splunk stats Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/stats) | Aggregating search results |
| [Splunk timechart Command](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/timechart) | Analyzing activity over time |
| [OpenSSH Documentation](https://www.openssh.com/manual.html) | SSH server and client documentation |
| [Zeek Documentation](https://docs.zeek.org/) | Understanding Zeek SSH protocol logs |
| [MITRE ATT&CK](https://attack.mitre.org/) | Understanding adversary tactics and techniques |
| [VirusTotal](https://www.virustotal.com/) | IP and domain reputation research |
| [SecRepo](https://www.secrepo.com/) | Security data sample repository |

---

## 🏁 Conclusion

SSH log analysis is an important part of server security monitoring because it provides visibility into remote connections, authentication activity, and SSH protocol behavior.

Using Splunk SIEM, security analysts can transform raw SSH logs into searchable events, identify unusual connection patterns, investigate authentication observations, and monitor remote-access activity.

This project provides practical experience with log ingestion, field extraction, SPL searches, SSH connection analysis, authentication monitoring, anomaly investigation, and security reporting.

**Keep practicing, monitor remote access carefully, and always validate your findings with supporting evidence.** 🔐
