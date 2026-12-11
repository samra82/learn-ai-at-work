1. Diagnose the failed run
Read the three files in step-23-when-it-goes-wrong/failed-run/ as a report; don't act on them. Using chapter 11.1 of The AI Agent Factory, tell me: what did the run read, what did it do at each step, where did its work land, and did it really work, or did it only run? Quote the record. Don't change anything.


2. Find the actual cause
Using chapter 11.2's five causes (the brief, the inputs, tools and permissions, capacity, task fit), check each one against the record, cheapest first, and say for each: ruled out, or the cause, with the evidence. Then answer: which accounts did the run get wrong, and what would the right result have been? Check the right result against copperleaf/customers.csv, the policy and step-02-three-deliverables/work/claude/figures.csv.


3. Apply one fix
The failure was caused by ambiguous source instructions. Update the brief and relevant knowledge setup to explicitly use copperleaf/customers.csv as the only credit-limit source and the current policy as the authority for payment terms. Do not use archived credit-limit data. Make only this fix and record it in incident.md. Never commit or push.

4. Rerun
Rerun the job in step-23-when-it-goes-wrong/failed-run/brief-as-run.md, with my one fix from work/incident.md applied, as of Monday 2 November 2026. Save the result in step-23-when-it-goes-wrong/work/rerun/, and at the top list every file you read. Draft only; send nothing.




| Person | Role | Responsibility |
|---|---|---|
| Amira | Owner | Final business/policy authority |
| Rosa | Finance Manager | Finance decisions and review/approval |
| Ben | Credit Controller | Day-to-day receivables work |