QuickFix ChatGPT Project
========================

Purpose
-------
This project lets internal teammates run the QuickFix FRAME -> FIND -> FIX -> FLAG workflow directly in the ChatGPT UI while reusing the existing automation assets that live under C:\Work\Projects\QuickFix. Nothing in the source repo is modified; these files only describe how to drive the workflow inside ChatGPT.

Source of Truth
---------------
1. Repository overview: C:\Work\Projects\QuickFix\README.md
2. Runtime catalogs: C:\Work\Projects\QuickFix\Runtime\*.json
3. Published scripts: C:\Work\Projects\QuickFix\Scripts\Powershell
4. Prompt templates: C:\Work\Projects\QuickFix\Scripts\Prompts
5. Artifact template: C:\Work\Projects\QuickFix\Templates\QF_Artifact_Template.md

How to Use with ChatGPT
-----------------------
1. Open ChatGPT and start a new conversation.
2. Paste the contents of prompts\workflow_system.yaml into the system or "custom instructions" field.
3. Supply ticket context: paste sanitized thread text, discovery outputs, and any JSON produced by Thread Prompt - summary.yaml.
4. Ask ChatGPT to follow templates\qf_artifact_outline.txt so it returns FRAME, FIND, FIX, FLAG notes plus customer-ready artifacts.
5. When scripts are needed, reference runtime\script_reference.json to pick the right collector/remediation helper and run it locally.
6. Keep the final artifact under C:\Work\Projects\QuickFix\Artifacts\<Company> following the original template.

Conversation Flow
-----------------
- Intake: Summarize the incident using Scripts\Prompts\Thread Prompt - summary.yaml (run via Thread Magic or ChatGPT) and feed the JSON back into the chat.
- Planning: Use the FRAME guidance embedded in prompts\workflow_system.yaml to build hypotheses and low-risk FIND steps.
- Execution: Run only the scripts that match the plan. Document outputs in the FIND/FIX sections of the artifact outline.
- Delivery: Copy ChatGPT's final notes into the official template at Templates\QF_Artifact_Template.md and store it under Artifacts/.

Operating Guidelines
--------------------
- Keep customer data in the local workspace; never upload artifacts or scripts that contain sensitive identifiers.
- Mention every script, data source, and assumption in the transcript so another analyst can replay the work.
- If an answer requires a change that the service desk cannot perform, capture it inside the FLAG section and mark it for escalation.
- Update runtime YAML/JSON files in this ChatGPTProject folder whenever new scripts or issue mappings land in the QuickFix repo.
