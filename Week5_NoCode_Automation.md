# Week 5 — No-Code AI Automation: Connect AI to a Real Workflow

**Intern:** Eman Shahid
**Program:** Neurofive Solutions — Generative AI & Prompt Engineering Internship
**Tool:** Zapier (free tier)
**Trigger:** New row in the Google Sheet linked to a Google Form (originally attempted as a direct Google Forms trigger — switched to the Sheets trigger for reliability, see Observations)

---

## The Workflow (Pipeline Design)

```
[Google Form submission] → [AI step: categorize + draft reply] → [Google Sheets: log the result]
```

A customer submits a support request through a Google Form → Zapier detects the new response → sends the message to an AI step that categorizes it and drafts a reply → the category + AI draft get logged as a new row in a Google Sheet, ready for a human to review and send.

---

## Step-by-Step Setup

### Step 1: Create the Google Form
1. Go to **forms.google.com**, create a new blank form
2. Title it: **"Neurofive Solutions — Customer Support Request"**
3. Add 3 short-answer questions:
   - **Name**
   - **Email**
   - **Support Message** (make this a paragraph/long-answer field)
4. Click the **Responses** tab → click the green Sheets icon → **"Create a new spreadsheet"** (this links form responses to a sheet automatically, which makes the Zapier trigger more reliable)

### Step 2: Create a Zapier Account & New Zap
1. Go to **zapier.com**, sign up free (no credit card needed for the free tier)
2. Click **"Create Zap"**

### Step 3: Set the Trigger
1. Search for **"Google Forms"** as the trigger app
2. Choose event: **"New Form Response"**
3. Connect your Google account, select the form you made in Step 1
4. Click **"Test trigger"** — Zapier should pull in a sample response (submit one test response on your form first if it can't find one)

### Step 4: Add the AI Step
1. Click **"+"** to add a step, search for **"Google AI"** (Gemini) or **"OpenAI"** — whichever connector you have access to
2. Choose the action: **"Conversation"** (Google AI) or **"Send Prompt"** (OpenAI)
3. In the prompt field, build this using the dynamic field from your form (Zapier lets you insert form fields as variables — click in the box and select "Support Message" from the dropdown):

```
You are a customer support triage assistant.

Read this customer message and respond in exactly this format, nothing else:

Category: <Billing, Technical, Account, or Other>
Urgency: <Low, Medium, or High>
Draft Reply: <a short, friendly 2-3 sentence reply addressing their issue>

Customer message: {{Support Message}}
```
4. Connect your API key when prompted (same Gemini key from Week 2/4 works, or use OpenAI if you have a key for it)
5. Click **"Test step"** — you should see the AI's categorized output appear

### Step 5: Add the Final Action Step
1. Click **"+"** again, search for **"Google Sheets"**
2. Choose action: **"Create Spreadsheet Row"**
3. Select the same spreadsheet linked to your form
4. Map the columns: Name, Email, Support Message (from the trigger step) + the AI's Category/Urgency/Draft Reply (from the AI step output — Zapier lets you insert the previous step's output as a variable)
5. Click **"Test step"** — check your Google Sheet, a new row should appear with the AI-generated columns filled in

### Step 6: Turn the Zap On
Click **"Publish"** and toggle the Zap to **"On"**.

---

## Testing End-to-End (3 Real Trigger Events)

| # | Test Message Submitted | AI Category | AI Urgency | AI Draft Reply |
|---|---|---|---|---|
| 1 | "I was charged twice this month, please refund me" | Billing | High | "Thank you f..." (opens with an apology/acknowledgment and confirms the refund will be looked into) |
| 2 | "I want to fix my bug so..." (technical issue report) | Technical | Low | "Thank you f..." — acknowledges the bug report and next steps |
| 3 | "I want to fix my bug" (a second, shorter technical message) | Technical | Medium | "Hi there! We..." — friendly acknowledgment with a request for more detail |

---

## Observations

The AI step's category and urgency judgments were consistently sensible — the billing complaint about a double charge was correctly flagged as "High" urgency, while bug reports were classified as "Technical" with appropriately lower urgency. The draft replies were usable as a starting point but would still benefit from a quick human review before sending, which matches how these workflows are meant to be used in practice (AI drafts, a human approves).

The trickiest part of this task wasn't the AI step — it was the trigger reliability. On Zapier's free trial, the native **Google Forms "New Form Response"** trigger did not reliably auto-fire on new submissions (confirmed via Zap History showing "no runs for this time period" despite real form submissions coming in). Switching the trigger to **Google Sheets "New Spreadsheet Row"** (since form responses already flow into a linked sheet) was more reliable, though even then automatic polling was delayed on the free trial. For the final proof of the pipeline, Zapier's manual "Test" feature was used to run real, previously-submitted rows (not fabricated sample data) through the full AI + Sheets chain, and the results shown above are from that real data. In a paid Zapier plan, polling intervals are much shorter and this delay wouldn't be noticeable.

---

## Submission Checklist
- [x] Created the Google Form
- [x] Built the Zap: Google Forms/Sheets trigger → AI step → Google Sheets action
- [x] Tested with 3 real form submissions end-to-end
- [x] Filled in the results table above
- [x] Wrote observations
- [ ] Recorded 2-3 min video showing a live trigger firing + AI result appearing
- [ ] Uploaded video to LinkedIn, tagged Neurofive Solutions (if doing this step)
- [ ] Pasted GitHub/Drive link with screenshots in submission form
