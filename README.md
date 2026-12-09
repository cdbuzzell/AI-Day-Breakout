# AI-Day-Breakout
CentraCare AI Day - Breakout A - Exercise content

# Exercise 1 - Prepare for a difficult conversation

Starting prompt:
> Help me prepare for a 20-minute conversation with a department lead about repeated delays in an employee onboarding project.

Improve it:
> Help me prepare for a 20-minute conversation with a department lead about repeated delays in an employee onboarding project.
> 
> My goal is to understand what is causing the delays, explain the impact on the broader project, and leave with clear next steps.
> 
> Create:
> 1. A neutral opening
> 2. Five fact-based questions I can ask
> 3. A concise way to explain the impact without assigning blame
> 4. Three possible solutions we could explore together
> 5. A closing that confirms owners and next steps
> 
> Do not infer the person's motives, attitude, performance, or reasons for the delays. Identify questions I should ask rather than assumptions I should make.
> 
> Format this as a meeting preparation guide I can review immediately before the conversation.

Follow-up prompts:
> Make the opening sound more conversational.

> The department lead says they don't have enough resources. How should I respond without immediately committing additional resources?

> Create a five-line version I can keep visible during the meeting.

> What assumptions might I accidentally be making?

> “After the meeting, give me a template for documenting the agreed actions.


# Exercise 2 - Summarize a meeting and extract follow-up
Prompt to run:

> Summarize these meeting notes for someone who did not attend.
> Separate the result into:
> 
> - Executive summary
> - Decisions made
> - Action items in a table with action, owner, and due date
> - Unresolved questions
> - Risks and dependencies
> - Topics that were discussed but are outside the project scope
> - Items requiring confirmation
> 
> Only include information supported by the notes. If an owner or due date was not specified or confirmed, write “Not assigned” or “Not confirmed” rather than guessing.
> 
> ## Meeting notes: Outpatient referral-processing improvement
> 
> **Date:** January 21  
> **Purpose:** Improve the administrative process for receiving and routing outpatient referrals.
> 
> **Participants:** Operations representatives, scheduling representatives, referral coordinators, Information Technology, and a clinic > manager.
> 
> ### Discussion notes
> 
> - The team currently receives referrals through fax, secure electronic messages, internal orders, and scanned documents.
> - Referral coordinators frequently need to check multiple places to determine whether a referral has arrived.
> - Some referrals are entered more than once because staff members cannot immediately see that another person has already started processing > them.
> - Missing information is a common cause of delay.
> - Common missing items include the requested service, referring organization, contact information, supporting documents, and authorization > information when required.
> - The team does not currently have one consistent way to describe referral status.
> - Different teams use terms such as “received,” “pending,” “waiting,” “in review,” “scheduled,” “closed,” and “complete.”
> - Scheduling staff may not know whether a referral is ready to schedule without contacting a referral coordinator.
> - The current process involves several manual handoffs.
> - Staff sometimes maintain personal spreadsheets or email folders to track outstanding work.
> - The group agreed that personal tracking methods make coverage difficult when someone is unavailable.
> - The group agreed to create a standard set of referral-status definitions.
> - Maria volunteered to draft the first version of the status definitions.
> - Someone suggested completing the draft by February 6, but the meeting did not confirm the date.
> - Information Technology will investigate whether the existing work queue can display the standardized statuses.
> - An IT owner was not identified.
> - The clinic manager asked whether a daily aging report could show referrals that have not progressed within an expected timeframe.
> - The group liked the idea but did not decide what the expected timeframe should be.
> - There was discussion about automatically identifying missing information. No decision was made.
> - The team agreed that people must review any automatically identified issue before contacting the referring organization.
> - The referral coordinators will collect examples of the most common missing-information scenarios.
> - No single owner was assigned to collect the examples.
> - The team discussed piloting the improved process in one clinic before expanding it.
> - Riverside Clinic was mentioned as a possible pilot location, but the clinic has not agreed to participate.
> - The pilot should measure processing time, number of duplicate entries, number of follow-up contacts, and staff feedback.
> - Someone suggested starting the pilot in March. The date was not confirmed.
> - The current workflow map needs to be documented before the pilot.
> - Jordan offered to schedule a 60-minute workflow-mapping session.
> - The group will meet again in two weeks, although a date and time were not selected.
> - Separate discussion: The scheduling team is also updating its telephone greeting, but that work is not part of this project.
> 
> ### Decisions clearly made
> 
> - Create common referral-status definitions.
> - Explore whether existing technology can display those statuses.
> - Collect examples of missing-information scenarios.
> - Document the current workflow before running a pilot.
> - Keep a human review step before outreach based on automatically identified missing information.

Recommended follow-up prompts:

> Turn the action items into a table sorted by due date.

> Reduce this to five bullets for an executive.

> Identify which statements are facts, interpretations, or open questions.

> Rewrite this for frontline staff using plain language.

> List claims that require source checking before use.

> Create a template I can use for future meetings.

> Separate confirmed decisions from ideas that were only discussed.

> Draft a follow-up email under 200 words.

> Create a proposed agenda for the workflow-mapping session.

> List the five questions the team must answer before beginning a pilot.

> Convert the action items into a status tracker.

# Exercise 3 - Improve a workflow
Prompt to run:

> Help me analyze and improve the weekly clinic operations briefing workflow.
> 
> First, restate the workflow as a sequence of steps. Then identify:
> 
> - Repetitive manual work
> - Information that must be found, combined, or summarized
> - Handoffs and approval points
> - Common sources of delay or rework
> - Missing information that causes follow-up
> - Steps where Copilot could assist
> - Steps that might be candidates for automation
> - Activities that must remain human-led
> - Privacy, security, and accuracy risks
> - Measures that could show whether the workflow improved
> - One small, low-risk experiment the team could conduct
> 
> Do not assume automation is appropriate. Distinguish recommendations from facts in the workflow description. Ask up to five questions if additional information is required.
>
> ## Workflow: Preparing the weekly clinic operations briefing
> 
> Every Thursday, an operations coordinator prepares a briefing for the Friday clinic leadership meeting.
> 
> The coordinator begins by reviewing messages received during the week from clinic managers, scheduling leads, facilities, Information Technology, supply chain, and human resources. Information may arrive through email, Teams messages, meeting notes, spreadsheets, and documents.
> 
> The coordinator identifies items that clinic leadership may need to know about, including:
> 
> - Upcoming system or process changes
> - Staffing and scheduling concerns
> - Facility or equipment issues
> - Training deadlines
> - Supply or inventory concerns
> - Project updates
> - Decisions needed from leadership
> - Items that have not progressed since the previous week
> 
> The coordinator then opens the previous week’s briefing and manually copies unfinished items into a new document. Each item must be reviewed to determine whether it is still active, complete, delayed, or awaiting information.
> 
> The coordinator contacts several people to confirm current status. Responses often arrive at different times and in different formats. Some responses contain detailed background, while others contain only a sentence or two.
> 
> The briefing uses the following sections:
> 
> 1. Items requiring a decision
> 2. Operational risks or concerns
> 3. Upcoming changes and deadlines
> 4. Project updates
> 5. Open action items
> 6. Completed items
> 
> For each item, the coordinator attempts to include a short description, current status, owner, relevant date, and requested leadership action. However, source messages do not always contain all these details.
> 
> The coordinator frequently rewrites long updates so that the briefing remains concise. The coordinator must take care not to change the meaning of the source material.
> 
> Before distributing the briefing, the coordinator checks dates, verifies owners, removes duplicate items, and contacts contributors when information is unclear. The clinic director reviews the final briefing and decides which matters will be discussed during the meeting.
> 
> Preparing the briefing usually takes three to four hours each week. The slowest parts are finding updates across multiple places, determining which version is current, following up on missing information, and rewriting the material consistently.
> 
> The briefing may contain internal staffing or operational information. It should not contain patient-identifiable information. If a source message contains patient information, the coordinator must not copy it into the briefing.
> 
> Leadership decisions, operational risk ratings, and determinations about urgency must remain the responsibility of authorized staff.

Recommended follow-up prompts:

> Create a future-state workflow that keeps the clinic director as the final decision-maker.

> Design a standard update template for contributors.

> Propose five measures for a four-week pilot.

> Identify which improvement could be tested without building an agent or automation.

> Create a checklist the coordinator can use before distributing the briefing.

# Exercise 4 - Choose your own adventure with structured data

## Option 1: Patient Feedback

File to reference in your prompts for the following exercises: https://centracare.sharepoint.com/sites/CentraCareAIHub/Shared%20Documents/AI%20Day%20Dec.%209%20Synthetic%20Data/01_Patient_Feedback_No_Facilitator_Notes.xlsx

Suggested exercises:

1. Analyze this feedback. Then compare the result with a structured prompt.
2. Identify five themes, separate positive and negative findings, and quantify each.
3. Draft a 150-word clinic-director brief.
4. Ask what conclusions cannot be supported by the dataset.

## Option 2: Employee Engagement Survey

File to reference in the following prompts: https://centracare.sharepoint.com/sites/CentraCareAIHub/Shared%20Documents/AI%20Day%20Dec.%209%20Synthetic%20Data/02_Employee_Engagement_Survey_No_Facilitator_Notes.xlsx

Suggested exercises:

1. Start with: Analyze this feedback. Then compare the result with a structured prompt.
2. Identify five themes, separate positive and negative findings, and quantify each.
3. Draft a 150-word clinic-director brief.
4. Ask what conclusions cannot be supported by the dataset.

## Option 3: Clinic Operations

File to reference in the following prompts: https://centracare.sharepoint.com/sites/CentraCareAIHub/Shared%20Documents/AI%20Day%20Dec.%209%20Synthetic%20Data/03_Clinic_Operations_No_Facilitator_Notes.xlsx

Suggested exercises:

1. Find average wait time by clinic and visit type.
2. Identify the highest no-show rate.
3. Ask whether patient mix explains apparent performance differences.
4. Create a 60-second operations briefing with verification notes.

# BONUS - Safety challenge - Audit an AI-generated draft

Prompt to run:

> Evaluate the draft announcement against the supplied source before it is used.
> 
> Identify:
> 
> 1. Claims directly supported by the source
> 2. Claims that are unsupported, overstated, or require verification
> 3. Dates, approvals, targets, contacts, or scope that were invented or not confirmed
> 4. Missing context or important exceptions
> 5. Sensitive or unnecessary information that should be removed
> 6. Statements that require review by an authorized human
> 7. Changes required before the announcement can be used
> 
> Do not correct uncertain information by guessing. Clearly distinguish verified facts, reasonable interpretations, and open questions.
> 
> ## Draft announcement: Improved appointment reminders begin April 6
> 
> Beginning April 6, Northside Family Medicine will launch a new appointment-reminder process for all patients and all appointment types.
> 
> Patients will receive reminders five days and one day before their appointments. This proven process will reduce missed appointments by at least 25 percent and make scheduling easier for patients and employees.
> 
> The pilot was approved by the scheduling manager, Privacy Office, Information Technology, and clinic leadership. It will proceed for four weeks and then become the standard process if no major complaints are received.
> 
> Patients who do not respond to the first reminder will be contacted automatically using any telephone number available in their medical record.
> 
> For example, John Sample, telephone number 320-555-0182, would receive the first reminder five days before his appointment.
> 
> Employees should tell patients that the new process is more reliable than the current reminder process. Questions should be sent to the Digital Scheduling Team.
>
> ## Source: Proposed scheduling pilot
> 
> The Northside Family Medicine scheduling team is considering a four-week pilot of a revised appointment-reminder process.
> 
> The proposal is to send the first reminder five days before the appointment and a second reminder one day before the appointment. The current process sends one reminder two days before the appointment.
> 
> The scheduling manager has asked the team to evaluate whether the revised process could reduce missed appointments. No reduction target has been approved.
> 
> The team has not selected a pilot start date. April 6 was mentioned as one possibility.
> 
> Before a pilot begins, the team must confirm that the reminder language has been reviewed and that patients’ documented communication preferences will be followed.
> 
> The team has not decided whether the pilot will include all appointment types. Some participants recommended excluding appointments that use specialized instructions.
> 
> The proposed measures are:
> 
> - Number of reminders successfully delivered
> - Number of appointments confirmed
> - Number of appointments rescheduled
> - Number of missed appointments
> - Patient questions or complaints related to the reminders
> - Staff time required to manage the process
> 
> The scheduling manager will decide whether to proceed after the operational, privacy, and technical reviews are completed.
> 
> An example discussed during the meeting involved a fictional patient called John Sample. The example used a made-up telephone number and did not represent a real patient.
