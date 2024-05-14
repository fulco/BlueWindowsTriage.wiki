# Blue Windows Triage Wiki

## Overview
The `BlueWindowsTriage` script is a PowerShell tool designed to perform rapid initial data collection on a potentially breached Windows system. It automates the process of gathering crucial information during the early stages of an incident response process, focusing on security, efficiency, and speed.

## Script Functionality
The script performs the following steps to collect relevant data from the targeted system:

1. **System Information**: Collects basic system details such as hostname, OS version, uptime, installed software, running processes, and network configuration. This information helps in understanding the overall state of the system and identifying any suspicious processes or software.
   - *Incident Response Use*: System information provides a baseline understanding of the compromised system, helping responders identify any anomalies or suspicious activities. It aids in determining the scope and impact of the incident.

2. **User and Group Information**: Gathers information about local user accounts, user groups, and recently created user accounts. This data can help identify any unauthorized or suspicious user accounts created during a potential breach.
   - *Incident Response Use*: User and group information helps identify any unauthorized or suspicious user accounts that may have been created by attackers. It enables responders to investigate and mitigate potential insider threats or compromised accounts.

3. **Event Logs**: Retrieves relevant event logs (Security, System, Application) from the last 24 hours and exports them to CSV files. Event logs can provide valuable insights into system activities, login attempts, and other security-related events.
   - *Incident Response Use*: Event logs are crucial for reconstructing the timeline of the incident and identifying key events such as successful/failed login attempts, system changes, and suspicious activities. They aid in determining the initial attack vector and the attacker's actions.

4. **Network Connections**: Captures active network connections and their details, including local and remote addresses, ports, and owning processes. Analyzing network connections can help identify any suspicious or unauthorized communication channels.
   - *Incident Response Use*: Network connection information helps identify any suspicious or unauthorized communication channels established by the attacker. It enables responders to detect data exfiltration attempts, command-and-control (C2) communication, and lateral movement within the network.

5. **Registry Analysis**: Analyzes critical registry keys related to autostart locations and exports their values to JSON files. Malware often leverages autostart locations to persist on the system, and examining these registry keys can reveal any malicious entries.
   - *Incident Response Use*: Registry analysis helps identify any malicious entries or modifications made by the attacker to ensure persistence on the system. It allows responders to detect and remove any unauthorized autostart programs or scripts.

6. **File System Analysis**: Performs a recursive search for recently modified files in critical system directories and collects file metadata and hashes. This step helps identify any suspicious or recently modified files that may be associated with the potential breach.
   - *Incident Response Use*: File system analysis enables responders to identify any suspicious or recently modified files that may be related to the incident. It helps detect malware, backdoors, or other malicious artifacts dropped by the attacker.

7. **Artifact Collection**: Collects additional artifacts such as PowerShell console history and browser history. These artifacts can provide insights into user activities and potentially malicious commands executed on the system.
   - *Incident Response Use*: Artifact collection provides valuable information about user activities and executed commands, which can help reconstruct the attacker's actions and identify any malicious scripts or commands used during the incident.

8. **Startup Items**: Collects startup items using `Get-CimInstance` to identify any suspicious programs or scripts configured to run automatically at system startup.
   - *Incident Response Use*: Startup item analysis helps identify any malicious programs or scripts that are configured to run automatically at system startup, ensuring persistence for the attacker. It allows responders to disable or remove these items to prevent further compromise.

9. **Browser Extension Collection**: Collects information about installed Firefox and Google Chrome extensions by searching user profiles and parsing manifest files. Malicious browser extensions can be used for data exfiltration or other unauthorized activities.
   - *Incident Response Use*: Browser extension analysis helps detect any malicious or suspicious extensions installed by the attacker. These extensions may be used for data exfiltration, credential stealing, or other unauthorized activities. Responders can remove or disable these extensions to mitigate the risk.

10. **Browser History Collection**: Collects browser history files from Chrome, Firefox, and Microsoft Edge. Browser history can reveal any suspicious or malicious websites visited by the user.
    - *Incident Response Use*: Browser history analysis provides insights into the user's browsing activities and can help identify any suspicious or malicious websites visited. It aids in determining the initial attack vector, such as phishing emails or drive-by downloads.

11. **Password File Search**: Searches for files containing the word "password" using `Get-ChildItem` to identify any potentially sensitive files that may contain login credentials.
    - *Incident Response Use*: Password file search helps identify any files that may contain sensitive login credentials. Attackers often search for such files to gain unauthorized access to systems or escalate privileges. Responders can secure and investigate these files to prevent further compromise.

12. **PowerShell History**: Collects user PowerShell history by searching for `ConsoleHost_history.txt` files in user profiles. PowerShell history can provide insights into executed commands and potential malicious activities.
    - *Incident Response Use*: PowerShell history analysis helps identify any malicious or suspicious PowerShell commands executed by the attacker. It provides valuable information about the attacker's tactics, techniques, and procedures (TTPs) and aids in incident investigation and containment.

13. **Shimcache Data**: Collects Shimcache data by exporting the Shimcache registry key to a .reg file. Shimcache contains information about executed programs and can help identify malicious executables.
    - *Incident Response Use*: Shimcache data helps identify recently executed programs, including malicious executables. It provides a historical record of executed files and can aid in determining the initial infection vector and the timeline of the attack.

14. **Prefetch Files**: Collects Prefetch files from `C:\Windows\Prefetch`. Prefetch files store information about recently executed programs and can assist in identifying malicious activities.
    - *Incident Response Use*: Prefetch file analysis helps identify recently executed programs, including malware or suspicious executables. It provides insights into the attacker's activities and can aid in reconstructing the timeline of the incident.

15. **Jump Lists**: Collects Jump Lists from user profiles. Jump Lists provide insights into recently accessed files and directories by applications, which can be useful for tracking user activities.
    - *Incident Response Use*: Jump List analysis helps track user activities and identify recently accessed files and directories. It can reveal files or folders accessed by the attacker and provide insights into their actions and interests.

16. **Windows Timeline**: Collects Windows Timeline data by exporting the relevant registry key and copying the `ActivitiesCache.db` files. Windows Timeline keeps track of user activities and can help in reconstructing user actions.
    - *Incident Response Use*: Windows Timeline analysis helps reconstruct user activities and actions taken on the system. It provides a chronological view of the user's interactions, which can be valuable for understanding the attacker's movements and identifying any suspicious activities.
	
17. **Scheduled Tasks**: Collects information about scheduled tasks including their names, paths, states, and actions.
   - *Incident Response Use*: Helps identify any malicious or unauthorized tasks scheduled to run at specified intervals, which can be leveraged by the attacker to maintain persistence.
   
18. **Service Information**: Gathers detailed information about system services, including their status, start type, and configuration.
   - *Incident Response Use*: Enables responders to pinpoint any suspicious or unauthorized services that may have been introduced by the attacker.
   
19. **Browser Cookies**: Collects browser cookies from Chrome, Firefox, and Microsoft Edge for further analysis.
   - *Incident Response Use*: Browser cookies can help track user sessions and identify malicious session hijacking or tracking.

20. **File Hashing**: Calculates hash values (SHA-256) of collected files and stores them in a CSV file. File hashes enable integrity verification and facilitate further analysis and comparison with known malware signatures.
    - *Incident Response Use*: File hashing allows responders to verify the integrity of collected files and compare them against known malware signatures. It helps identify any malicious files or artifacts associated with the incident and aids in malware analysis and threat intelligence sharing.

21. **Logging**: Includes logging functionality to record the script's actions, timestamps, and any encountered errors. The log file is saved as `script_log.txt` in the output directory.
    - *Incident Response Use*: Logging provides a detailed record of the script's execution, including timestamps and any errors encountered. It helps maintain an audit trail of the data collection process and facilitates troubleshooting and quality assurance.

22. **Output Compression**: Compresses the output directory into a ZIP file for easy transfer and removes the original directory to save space.
    - *Incident Response Use*: Output compression ensures the collected data is packaged into a single, portable file for easy transfer to a secure analysis environment. It helps maintain the integrity and confidentiality of the collected evidence during the transfer process.

## Output and Analysis
The script generates an output directory named `C:\IncidentResponse\yyyyMMdd_HHmmss` (timestamp-based) to store all the collected data. The data is saved in various formats such as JSON, CSV, and TXT files, depending on the type of information.

The collected data can be analyzed by incident responders to identify suspicious activities, malicious artifacts, and potential indicators of compromise. Some key areas to focus on during analysis include:

- Unusual user accounts or group memberships
- Suspicious processes or services running on the system
- Anomalous network connections or communication patterns
- Malicious entries in autostart locations or registry keys
- Recently modified or created files in critical system directories
- Suspicious PowerShell or browser history
- Unauthorized browser extensions
- Sensitive files containing passwords or login credentials

The script also generates a log file named `script_log.txt` in the output directory, which records the script's actions, timestamps, and any encountered errors. This log file can be helpful for troubleshooting and auditing purposes.

After the script finishes execution, the output directory is compressed into a ZIP file with the same name as the directory. This ZIP file can be easily transferred to a secure location for further analysis and investigation.

## Conclusion
The `BlueWindowsTriage` script is a powerful tool for rapid initial data collection during incident response. By automating the process of gathering crucial system information, the script enables incident responders to quickly assess the situation and identify potential indicators of compromise. The collected data provides a solid foundation for further analysis and investigation, helping organizations respond effectively to security incidents.

It is important to note that while the script automates the data collection process, it should be used by trained professionals who can interpret the results and perform in-depth analysis. The script is not a replacement for a comprehensive incident response plan but rather a tool to aid in the initial stages of the process.

As with any incident response tool, it is crucial to regularly update the script to address new security threats, system changes, and best practices. Organizations should also ensure that the script aligns with their security policies and legal requirements for handling sensitive data.

By leveraging the `BlueWindowsTriage` script, incident responders can streamline their initial data collection efforts, saving valuable time and resources during critical incidents. The script's modular design allows for easy customization and extension to fit specific organizational needs and requirements.
