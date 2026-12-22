# New Hire Q&A Agent (n8n + Google Gemini, no code)

An AI onboarding assistant I built in **n8n**. New hires chat with "Onboarding Buddy" to ask questions like *"What should I bring on my first day?"* or *"When is my 30-day check-in?"*. The agent answers from an onboarding FAQ and, when it needs someone's personal dates, **decides by itself** to look them up in the onboarding tracker in Google Sheets.

![Agent workflow](agent-workflow.png)


## Watch the demo

▶️ [Watch the New Hire Q&A Agent demo](https://www.loom.com/share/e8f018894c5f4f278722317bf55b2582)

See the agent find a new hire's check-in date and send a sensitive pay question to People Operations.

▶️ Related project: [Watch the New Hire Onboarding Automation demo](https://www.loom.com/share/18c7c58c6e8a45b7b0e3117945b2e6a2)

---

## The problem

New hires ask People Operations the same questions again and again: where to go on day one, what to bring, when training is due, when their check-ins are. Each answer is simple, but together they take up a lot of HR time, and new hires often wait for a reply.

## What the agent does

- **Answers onboarding questions** from a company FAQ: first day, equipment, mandatory training, check-ins and probation, hybrid and remote work, pay and benefits basics, time off and contacts.
- **Looks up a hire's own details** (first day, work location, equipment, system access and 30/60/90-day dates) in the New Hire Tracker, using their full name.
- **Follows HR guardrails:**
  - Shares only the details of the person who gave their name, and never lists other employees.
  - Never makes up dates, policies, pay or benefits details.
  - Gives no legal, medical or tax advice, and refers questions about absences, maternity or parental leave, accommodation, short-term and long-term disability, insurance claims and pay to People Operations.

## Examples

**Looking up a hire's 30-day check-in** (the agent calls the Look Up New Hire tool and finds Priya Shah's row in the tracker):

![Lookup example](agent-lookup.png)

**Sending a maternity leave pay question to People Operations instead of guessing:**

![Leave question example](agent-leave-question.png)

**Refusing to list other employees:**

![Privacy example](agent-privacy.png)

## How it is built

| Node | Role |
|---|---|
| When chat message received | The chat window where new hires type their questions |
| AI Agent | Decides how to answer, following the system message (role, rules and FAQ) |
| Google Gemini Chat Model | The language model that understands questions and writes answers |
| Simple Memory | Remembers earlier messages in the same conversation, such as the hire's name |
| Look Up New Hire (Google Sheets Tool) | Finds one hire's row in the New Hire Tracker by full name; the agent fills in the name itself |

The agent's instructions are in [`onboarding-agent-instructions.txt`](onboarding-agent-instructions.txt). I wrote and reviewed the FAQ and the HR rules for a fictional company, Himalayan Technology in Toronto, including Ontario mandatory training such as the Accessibility for Ontarians with Disabilities Act (AODA).

## How it connects to my other projects

1. [New Hire Onboarding Automation](https://github.com/swatipeopleops56-pbp/hr-onboarding-automation-n8n) collects each hire's details and writes them to the New Hire Tracker.
2. [HR Onboarding Dashboard](https://github.com/swatipeopleops56-pbp/hr-onboarding-dashboard) shows onboarding data in Excel and Data Studio.
3. **This agent** reads the same tracker to answer new hires' questions.

## Files

| File | What it is |
|---|---|
| `new-hire-qa-agent.json` | The n8n workflow. Import it into n8n to see or reuse it. |
| `onboarding-agent-instructions.txt` | The agent's system message: role, rules and onboarding FAQ |
| `agent-workflow.png` | Screenshot of the workflow canvas |
| `agent-lookup.png`, `agent-leave-question.png`, `agent-privacy.png` | Example conversations |

## How to use it

1. In n8n, create a new workflow, open the **⋯** menu and choose **Import JSON**. Select `new-hire-qa-agent.json`.
2. Get a free Gemini API key from Google AI Studio and add it to the **Google Gemini Chat Model** node.
3. Connect your own Google account in **Look Up New Hire** and point it at a sheet with a **Full Name** column (for example, the tracker from my onboarding automation).
4. Click **Open chat** and ask a question.

The workflow file contains no API keys or passwords. Credentials are stored separately in n8n.

## Limitations and next steps

- **No identity check.** Anyone who types another person's name can see that person's dates. In a real company, employees would sign in first (for example, with their work email or employee ID), and the agent would only look up the signed-in person.
- **FAQ in the system message.** For a longer handbook, I would move the FAQ to a document the agent searches, so HR can update it without editing the workflow.
- **Ideas for later:** answer in French as well as English, send unanswered questions to the #people-team Slack channel, and remind hires of upcoming check-ins.

All names, emails and company details are made up. No real employee data was used. Because the free Gemini tier may use inputs to improve Google's products, real employee data should never be sent to it.

## About this project

I designed the agent's role, rules and FAQ from my People Operations experience, and built and tested every node myself in n8n, using Claude as a guide while learning.

**Swati Sabharwal**, HR / People Operations professional, Toronto
[LinkedIn: Swati Sabharwal](https://www.linkedin.com/in/swati-m-28aa1a97/)
