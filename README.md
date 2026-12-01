# Case Creation & Playbook Initiation Walkthrough (LetsDefend)

Simple, practical lab notes covering how to claim a phishing alert (`EventID: 257`), open a case, start the playbook, and pull basic email clues from alert details.

## Lab Overview
- **Platform:** LetsDefend (SOC Simulation Environment)
- **Alert Investigated:** `EventID: 257` — *SOC282 - Phishing Alert - Deceptive Mail Detected*
- **Focus Area:** Claiming Ownership, Case Creation, Starting a Playbook, and Basic Email Parsing

## Quick Steps
- **Claim the alert:** Click **Take Ownership** on the phishing alert (`EventID: 257`) so it moves to your **Investigation Channel**.
- **Open a case & start the playbook:** Hit **Create a Case**, then click **Start Playbook** in Case Management to load your step-by-step checklist.
- **First step (Parse Email):** Grab the email basics—sender, recipient, timestamp, and any weird content or attachments.
- **Smart workflow:** Keep the playbook tab open on the side, open a second tab back to the alert details, and jot down everything you find in a text note as you go.

## Questions & Findings
1. **What is the "type" of the alert?**
   - **Answer:** `Exchange`
2. **When was the alert generated?**
   - **Answer:** `May, 13, 2024, 09:22 AM`
3. **What is the email's SMTP address?**
   - **Answer:** `103.80.134.63`
4. **What is the source address?**
   - **Answer:** `free@coffeeshooop.com`
5. **What is the destination address?**
   - **Answer:** `Felix@letsdefend.io`

## Disclaimer
This documentation is for educational and lab practice purposes in a simulated training environment.