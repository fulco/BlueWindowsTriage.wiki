# Blue Windows Triage RTR

**Blue Windows Triage RTR** is a comprehensive PowerShell script designed for incident response and digital forensics on Windows systems. Tailored for compatibility with CrowdStrike's Real Time Response (RTR) platform, this script facilitates efficient data collection, system analysis, and artifact gathering to support cybersecurity investigations.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Changes for RTR Compatibility](#changes-for-rtr-compatibility)
- [Logging and Error Handling](#logging-and-error-handling)
- [Output Structure](#output-structure)
- [Contributing](#contributing)
- [License](#license)

## Introduction

In the realm of cybersecurity, rapid and thorough incident response is crucial for mitigating threats and understanding breaches. **Blue Windows Triage RTR** empowers security teams by automating the collection of critical system information and artifacts necessary for effective investigation. By leveraging CrowdStrike RTR's capabilities, this script ensures that data collection is both efficient and minimally invasive, adhering to the constraints and best practices of RTR environments.

## Features

- **Administrative Privilege Check**: Ensures the script is run with necessary permissions.
- **System Information Collection**: Gathers hostname, OS version, uptime, installed software, and running processes.
- **Startup Items Extraction**: Retrieves startup commands from registry locations.
- **User Information**: Collects local users, groups, and recent user account activities.
- **Event Log Collection**: Extracts recent events from Application, Security, and System logs.
- **Network Connections**: Captures current network connections using `netstat`.
- **Registry Data**: Exports startup-related registry keys and Shimcache data.
- **Browser Data Collection**: Gathers artifacts from Firefox, Chrome, Edge, and Brave browsers.
- **Browser Extensions**: Lists installed browser extensions for Firefox, Chrome, and Edge.
- **Additional Artifacts**: Includes password files, PowerShell history, Prefetch files, and Jump Lists.
- **File Hashing**: Generates SHA256 hashes for all collected files to ensure integrity.
- **Error Logging**: Robust error handling with batch processing to log errors without interrupting the script.
- **Backup Compression**: Compresses all collected data into a ZIP archive for easy storage and transfer.
- **Modular Design**: Organized into functions for readability and maintainability.

## Prerequisites

- **Operating System**: Windows 7 or later.
- **Permissions**: Administrative privileges are required to execute the script.
- **PowerShell Version**: PowerShell 5.1 or later is recommended.
- **CrowdStrike RTR Access**: Ensure you have the necessary permissions and access to run scripts within the RTR environment.

## Installation

1. **Download the Script**: Clone the repository or download the script directly from GitHub.

   ```bash
   git clone https://github.com/your-repo/BlueWindowsTriageRTR.git
   ```

2. **Navigate to the Directory**:

   ```bash
   cd BlueWindowsTriageRTR
   ```

3. **Review the Script**: Before execution, it's advisable to review the script to understand its operations and ensure it aligns with your organization's policies.

## Usage

To execute the **Blue Windows Triage RTR** script, follow these steps:

1. **Open PowerShell as Administrator**:

   - Right-click on the PowerShell icon and select **Run as Administrator**.

2. **Navigate to the Script Directory**:

   ```powershell
   cd path\to\BlueWindowsTriageRTR
   ```

3. **Execute the Script**:

   ```powershell
   .\BlueWindowsTriageRTR.ps1 -outputDir "C:\IncidentResponse\20240427_153000"
   ```

   - **Parameters**:
     - `-outputDir`: *(Optional)* Specifies the directory where collected data and logs will be stored. Defaults to `C:\IncidentResponse\{Timestamp}`.

4. **Monitor Execution**:

   - The script will log its activities to `script_log.txt` within the specified output directory.
   - Errors encountered during execution will be logged to `error_log.txt`.

5. **Review Collected Data**:

   - Upon completion, the script compresses the collected data into a ZIP archive for easy transfer and storage.

## Configuration

While the script is designed to work out-of-the-box, you can customize its behavior through parameters and by modifying specific sections within the script:

- **Output Directory**: Use the `-outputDir` parameter to specify a custom path for data collection.
- **Log File Paths**: Modify the paths within the script if you prefer logs to be stored in different locations.
- **Artifact Paths**: Adjust the paths for specific artifacts (e.g., browser data) if your environment uses non-standard directories.

## Changes for RTR Compatibility

To ensure seamless operation within CrowdStrike RTR environments, several modifications were implemented in the original script:

1. **Removed Background Jobs**:

   - **Original Issue**: The initial script utilized `Start-Job` and background jobs for parallel processing, which are unsupported in RTR.
   - **Change Implemented**: Converted all parallel tasks into sequential functions, ensuring compatibility with RTR's execution model.

2. **Replaced Unsupported Cmdlets**:

   - **Original Issue**: Certain cmdlets like `Get-NetTCPConnection` and `Get-WinEvent` may not function correctly within RTR.
   - **Change Implemented**:
     - Replaced `Get-NetTCPConnection` with `netstat -ano` for network connections.
     - Used `Get-EventLog` instead of `Get-WinEvent` for broader compatibility.

3. **Simplified WMI/CIM Queries**:

   - **Original Issue**: Complex WMI or CIM queries can be resource-intensive and may face restrictions in RTR.
   - **Change Implemented**: Streamlined system information retrieval using more efficient and compatible cmdlets.

4. **Enhanced Error Handling**:

   - **Original Issue**: Limited error handling could cause the script to terminate unexpectedly.
   - **Change Implemented**: Introduced robust `try-catch` blocks and a global error logging mechanism to capture and log errors without halting execution.

5. **Function Modularization**:

   - **Original Issue**: Monolithic script structure hindered readability and maintenance.
   - **Change Implemented**: Organized the script into discrete functions for each data collection task, enhancing clarity and facilitating troubleshooting.

6. **Avoidance of Complex Mutexes**:

   - **Original Issue**: The original script used mutexes for synchronized logging, which can be unnecessary in RTR's single-threaded execution.
   - **Change Implemented**: Simplified error logging without relying on threading primitives, ensuring smoother operation within RTR.

7. **Optimized Logging Mechanism**:

   - **Original Issue**: High-frequency logging could overwhelm RTR's logging system.
   - **Change Implemented**: Implemented batch processing for error logs, writing to disk only after accumulating a set number of errors.

## Logging and Error Handling

Effective logging is vital for incident response and post-incident analysis. **Blue Windows Triage RTR** incorporates a robust logging mechanism:

- **Transcript Logging**: All script activities are recorded in `script_log.txt` using PowerShell's `Start-Transcript` and `Stop-Transcript` cmdlets.
- **Error Logging**: Errors are captured using a global error list and written to `error_log.txt` in batches of 100 to minimize performance impact.
- **Execution Time**: The total execution time of the script is logged for performance monitoring.
- **Final Backup Verification**: The script verifies the creation of the ZIP archive and logs success or failure accordingly.

## Output Structure

Upon execution, the script organizes collected data into a structured directory hierarchy:

```
C:\IncidentResponse\YYYYMMDD_HHMMSS\
│
├── CE\                        # Chrome and Edge data
├── FF\                        # Firefox data
├── BB\                        # Brave Browser data (if installed)
├── PreFetch\                  # Prefetch files
├── JumpLists\                 # Jump List files
├── PasswordFiles\             # Collected password-related files
├── PowerShellHistory\         # PowerShell history files
├── BrowserExtensions\
│   ├── FirefoxExtensions.txt
│   └── ChromeEdgeExtensions.txt
├── SystemInfo.json
├── StartupItems.json
├── UserInfo.json
├── EventLogs\
│   ├── Application_YYYYMMDD_HHMMSS.xml
│   ├── Security_YYYYMMDD_HHMMSS.xml
│   └── System_YYYYMMDD_HHMMSS.xml
├── NetworkConnections.txt
├── Registry_Run.json
├── Registry_RunOnce.json
├── Registry_RunHKCU.json
├── Registry_RunOnceHKCU.json
├── Shimcache.reg
├── Hashes.csv
├── script_log.txt
├── error_log.txt
└── IR-YYYYMMDD_HHMMSS.zip
```

- **JSON Files**: Provide structured data for system info, startup items, user info, and registry data.
- **XML Files**: Contain exported event logs for detailed analysis.
- **TXT Files**: Include network connections and error logs.
- **CSV Files**: List file hashes for integrity verification.
- **ZIP Archive**: Consolidates all collected data into a single compressed file for easy transfer.

## Contributing

Contributions to **Blue Windows Triage RTR** are welcome! To contribute:

1. **Fork the Repository**: Click the **Fork** button on the repository page.

2. **Create a Branch**:

   ```bash
   git checkout -b feature/YourFeatureName
   ```

3. **Commit Your Changes**:

   ```bash
   git commit -m "Add feature X"
   ```

4. **Push to the Branch**:

   ```bash
   git push origin feature/YourFeatureName
   ```

5. **Open a Pull Request**: Navigate to the repository and click **Compare & pull request**.

Please ensure your contributions adhere to the project's coding standards and include relevant documentation.

## License

This project is licensed under the [MIT License](LICENSE).

---

**Disclaimer**: Use this script responsibly and ensure compliance with your organization's policies and applicable laws. Unauthorized access or data collection can have legal and ethical implications.