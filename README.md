<h1>Linux Log File Analysis, Automation, and SIEM Visualization</h1>



<h2>Description</h2>
This project explores core Security Operations Center (SOC) tasks through manual log analysis, Python automation, and visualization in Splunk. It begins with reviewing logs for suspicious activity, then uses a Python script to identify and export relevant entries, and concludes with Splunk to search, analyze, and visualize security events.


<h2>Languages and Utilities Used</h2>

- <b>Python</b> 


<h2>Environments Used </h2>

- <b>Windows 10</b>(21H2)
- <b>Visual Studio Code</b>
- <b>Splunk</b>

<h2>Program walk-through:</h2>
<h3>Linux Log File Analysis</h3>

<p align="center">
<b></b>Download the Linux Log File and take note of the first 20 lines:<br/>
 <br />
<img width="1403" height="841" alt="Screenshot 2026-12-07 163923" src="https://github.com/user-attachments/assets/db54c66c-5e82-4ee4-ad1b-f2e3d590c291" />
 
<br />
<br />
<b>Make an excel sheet and record the suspicious activity from the first 20 lines  <br/>
<br />
<img width="1107" height="500" alt="image" src="https://github.com/user-attachments/assets/306c8707-3728-4827-acee-af01d5643cd3" />

<br />
<br />
<b>Write a summary stating findings:<br/>
<br />
Summary of Findings

On June 14, between 15:16:01 and 15:16:02, two failed SSH authentication attempts originated from IP address 218.188.2.4. An associated “user unknown” message indicates that at least one attempt involved an unrecognized username.

On June 15, at 02:04:59, ten failed SSH authentication attempts targeted the root account from hostname 220-135-151-1.hinet-ip.hinet.net. The concentration of failures within one second is consistent with possible automated brute-force activity. The reviewed entries do not establish successful authentication or system compromise.

At 04:06:20 on June 15, logrotate reported an abnormal exit with status code 1. This indicates an operational error requiring further investigation. The available evidence does not establish a connection between this error and the authentication failures.

Recommended Follow-Up

Review surrounding authentication logs for successful logins associated with the identified sources, determine whether the activity was authorized, and investigate the cause of the logrotate error."			

<h3>Automation</h3> 
<br />
<br />
<b></b>Install or open VS code and create a new Python file called log_analysis.py, use the same Linux log file, then write the log analysis script.
The script is telling VS Code to open up the Linux log file and analyze each line for "failed password," or "unauthorized user," or "authentication failure," etc.
Any of the lines that have those keywords is then compiled into a list called "suspicious entries." <br/>
<br/>
<br/>
# log_analysis.py
# Step 1: Open and read log file
with open("Linux_2k.log", "r", encoding="utf-8") as file:
logs = file.readlines()
# Step 2: Focus on lines 200–500
subset_logs = logs[199:500] # Python is 0-based index
# Step 3: Search for suspicious patterns
7
suspicious_entries = []
for line in subset_logs:
if "Failed password" in line:
suspicious_entries.append(("Failed Login", line.strip()))
elif "authentication failure" in line:
suspicious_entries.append(("Auth Failure", line.strip()))
elif "user unknown" in line or "invalid user" in line:
suspicious_entries.append(("Unknown User", line.strip()))
# Step 4: Print Results
print("=== Suspicious Log Entries (Lines 200–500) ===")
for entry_type, entry in suspicious_entries:
print(f"[{entry_type}] {entry}")
print(f"\nTotal suspicious entries found:
{len(suspicious_entries)}")
<br />
<br />
<b>The screenshot below shows the separate list that all of the suspicious activity was gathered into.
<img width="1127" height="897" alt="Screenshot 2026-12-01 191400" src="https://github.com/user-attachments/assets/03f106ea-3bb9-408b-a030-d43d45bcbb29" />
<br/>
 <br/>
 In the VS Code terminal run "python log_analysis.py". This command identified the suspicious activity, type, and corresponding line. Since it is summarized it is easy to save and download it as a file.
 <img width="691" height="931" alt="Screenshot 2026-12-01 184319" src="https://github.com/user-attachments/assets/f15be072-9c64-4c22-a7c4-33421529280d" />
<br/>
 <br/>
 <br/>
 <h3>Log Analysis and Visualization with Splunk</h3>
 <br/>
 <b>Download and set up Splunk. Then download the same Linux Log File as before.</b>
 <br/>
 <img width="1326" height="631" alt="Screenshot 2026-12-01 194455" src="https://github.com/user-attachments/assets/9f5a686d-a2e4-433a-8c41-c470eaff5ae1" />
 <br/>
 <br/>
<b>Then plug this into Splunk's search bar. "source="Linux2k.log" host="LAPTOP-8LP9R63O" sourcetype="Linux" ("Failed
password" OR "authentication failure" OR "invalid user" OR "user unknown")"</b>
<br/>
<img width="761" height="328" alt="Screenshot 2026-12-01 195531" src="https://github.com/user-attachments/assets/9c4a9843-0c76-4d04-bb37-7ed206baf4e5" />

<br/>
This will make it so that only brute-force attempts or unauthorized access attempts are shown. There is a set of repeated failed attempts from the same IP addressonly seconds apart. This can be seen in the "Events View" or it can be seen in the "patterns" view as well.
<br/>
<br/>
<img width="1225" height="575" alt="Screenshot 2026-12-01 200452" src="https://github.com/user-attachments/assets/2664aa73-67eb-4f7c-9716-aed4dc6a4d12" />
<br/>
<b>Since we can see that there is a clear pattern, we know that these attempts were systematic, not random.</b>
<br/>
<br/>
From the "statistics view" we can see that there is 1 IP with a high event count, and the attacker is consistenly trying to gain root access. 
<br/>
<img width="1806" height="887" alt="Screenshot 2026-12-01 200927" src="https://github.com/user-attachments/assets/c7606f49-c8e9-4fec-a673-38425b541ff6" />
<br/>
<br/>
<b>The visualization view shows a line graph with the times that the failed events occurred. The high peaks mean those were failed attempts in a short period of time. With the constant attempts to get "root" control, and the time frame in which it was happening, we can conclude that this was a bute-force attempt.</b>
<br/>
<br/>
<img width="1840" height="946" alt="Screenshot 2026-12-01 201132" src="https://github.com/user-attachments/assets/be3174eb-f5e3-41cc-b977-4224360937b0" />


</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
