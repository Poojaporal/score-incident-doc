name: score-job-monitoring-incident-management
 
description:
Use this skill for monitoring scheduled jobs, identifying failures, analyzing incidents, and performing rerun or recovery actions in SCORE environments (AS400 / MBS001 PROD).
 
Trigger when a ticket involves job failures, abnormal job execution, missing outputs, or dependency issues.
 
Covers end-to-end workflow including job monitoring, incident identification, root cause analysis, resolution, rerun, and validation.
 
Always use this skill when the user mentions: "job failure", "job not completed", "MSGW", "abnormal end", "job rerun", "dependency issue", "AS400 job", "batch job failure".
 
---
 
# SCORE Job Monitoring & Incident Management Skill
 
This skill guides Claude through the complete workflow for monitoring jobs, handling incidents, analyzing failures, and ensuring successful job execution with minimal business impact.
 
---
 
## Step 1 — Read the Ticket
 
Before running any commands, extract the following key details:
 
| Field | What to look for |
|------|----------------|
| System type | AS400 / MBS001 (PROD) |
| Alert / error message | Job started, MSGW, abnormal end, job not started |
| Job name | Affected job name |
| Time of failure | When did the job fail |
| Dependency | Any upstream/downstream job dependency |
| PO confirmation | Whether confirmation received or not |
 
---
 
## Step 2 — When to Use
 
Use this skill when:
 
- A job fails or goes into an abnormal state  
- An incident is triggered for job failure  
- Job output is incorrect or incomplete  
- Dependencies between jobs are broken  
- Rerun or recovery actions are required  
 
---
 
## Step 3 — Core Workflow
 
### 3.1 Job Monitoring
 
- Continuously monitor job schedules and execution status  
- Check job completion, delays, or failures  
- Validate job outputs and logs  
 
---
 
### 3.2 Incident Identification
 
- Receive alerts/incidents from monitoring tools  
- Identify impacted job and system  
- Categorize severity (High / Medium / Low)  
 
---
 
### 3.3 Root Cause Analysis
 
- Analyze job logs and error messages  
 
Check for:
 
- File availability issues  
- Database issues  
- Dependency failures  
- System/environmental issues  
 
Identify the exact reason for failure  
 
---
 
### 3.4 Resolution / Action
 
Fix the issue based on root cause:
 
- Restart services if required  
- Correct data or file issues  
- Fix dependency problems  
- Coordinate with dependent teams if needed  
 
---
 
### 3.5 Job Rerun
 
- Rerun failed jobs after fixing the issue  
 
Ensure:
 
- No duplicate data  
- Dependencies are satisfied  
 
- Monitor rerun until successful completion  
 
---
 
### 3.6 Validation
 
- Confirm job completed successfully  
- Validate output/data correctness  
- Ensure downstream jobs are not impacted  
 
---
 
### 3.7 Decision Rules
 
- If failure is due to dependency → Fix dependency first, then rerun  
- If data issue → Correct data before rerun  
- If system issue → Restart/recover system before rerun  
- If repeated failure → Escalate to L2/L3 or development team  
 
---
 
## Common Issues
 
- Missing input files  
- Job dependency failure  
- Database connection issues  
- Timeout or performance issues  
- Incorrect job configuration  
 
---
 
## Outcome
 
- Jobs are successfully executed  
- Incidents are resolved quickly  
- Business impact is minimized  
 
---
 
## Reference
 
- Internal incident tracking / documentation links (SharePoint / Excel / logs)
https://mckessoncorp-my.sharepoint.com/:x:/r/personal/krishnaveni_gangarapu_mckesson_com/Documents/Microsoft%20Teams%20Chat%20Files/incident%20jan%20to%20march%204.xlsx?d=w6040d7b52f584dfd83fde981a1fc9447&csf=1&web=1&e=t2NK6o
 
