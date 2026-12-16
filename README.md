# AI Builder + Power Automate: Email Classification and LLM Auto-Reply
 
An intelligent email-triage workflow for a **student help centre**. Incoming student inquiries are classified by a custom **AI Builder text classification model**, trained on data in **Dataverse**. A **Power Automate** flow checks the model's confidence and sends each email down a category-specific branch, where an **LLM prompt** drafts the reply, the email is answered automatically and then filed into the right folder for the responsible staff.
 
> 📄 Step-by-step notes and screenshots are in the Word document in this repository.
 
---
 
## Architecture
 
```mermaid
flowchart TD
    E[Incoming student email] --> T[Power Automate trigger]
    T --> C[AI Builder<br/>Classify into custom categories]
    C --> R{Results empty?}
    R -- yes --> X1[Terminate]
    R -- no --> CS[Compose: Score<br/>Compose: Type]
    CS --> L{Score < 0.70?}
    L -- yes --> X2[Terminate<br/>or route to human review]
    L -- no --> S{Switch on category}
    S -- Facilities Information --> P1[Run a prompt - LLM] --> RE1[Reply to email V3] --> M1[Move email V2<br/>Facilities folder]
    S -- Financial Aid --> P2[Run a prompt - LLM] --> RE2[Reply] --> M2[Move email]
    S -- Exams --> P3[Run a prompt - LLM] --> RE3[Reply] --> M3[Move email]
    S -- Default --> H[Human review]
```
 
---
 
## 1. Training Data (Dataverse)
 
The AI Builder classification model must be trained on a **Dataverse** table; it does not accept other data sources.
 
**Table: `Campus_Inquires`** ("records of inquiries submitted by students")
 
| Text (inquiry) | Category (label) |
|---|---|
| Am I eligible for a tuition fee waiver…? | Financial Aid |
| Are laptops allowed during the test…? | Exams |
| Are there bike racks near Building…? | Facilities Information |
| Can I bring a bilingual dictionary? | Exams |
 
Each row needs a **text** column (the inquiry) and a **tag** column (the category).
 
---
 
## 2. AI Builder Model
 
- **Model type**: custom text **category classification**
- **Model name**: `Classify Emails - School Support`
- **Steps**: select the Dataverse table and its text and tag columns → **train** → review the performance → **publish**
 
**Test example**
 
| Input text | Predicted type | Score |
|---|---|---|
| *"i need some money like schalorship"* | **Financial Aid** | **0.7275** |
 
The model classifies correctly even with informal wording and spelling mistakes.
 
---
 
## 3. Power Automate Flow
 
### Step 1: trigger and classify
- Trigger: **Manually trigger a flow** during development. In production, use *When a new email arrives (Outlook)*.
- Action: **AI Builder → Classify into custom categories**, with the email body as `Text` and the language detected automatically.
 
### Step 2: handle empty results
A **Condition** checks whether the model returned any result. If not, the flow **terminates**.
 
```
outputs('Classify_into_custom_categories')?['body/responsev2/predictionOutput/results']
```
 
### Step 3: extract the score and type (Compose)
The model returns a JSON array, so two **Compose** actions pull out the top prediction:
 
```
Score: outputs('Classify_into_custom_categories')?['body/responsev2/predictionOutput/results']?[0]?['score']
Type:  outputs('Classify_into_custom_categories')?['body/responsev2/predictionOutput/results']?[0]?['type']
```
 
### Step 4: confidence threshold
A **Condition** checks whether the score is **below 0.70**. If it is, the model is not confident enough. The flow then terminates, or it can forward the original email to a person for **manual review**.
 
### Step 5: route by category (Switch)
A **Switch** on the predicted `Type` has one case per category. In each case:
1. **Run a prompt**: a built-in LLM drafts an answer to the student's question, with instructions specific to that category.
2. **Reply to email (V3)**: sends the generated answer to the student.
3. **Move email (V2)**: files the email into the matching folder (for example *Facilities information*) for the responsible staff.
 
The **Default** case catches anything that doesn't match a known category.
 
---
 
## Key Concepts Demonstrated
- Training, testing and publishing a custom **AI Builder** model on **Dataverse**
- Calling AI models from **Power Automate**
- Parsing JSON outputs with **expressions** (`outputs()`, `?[]`) and **Compose**
- Defensive flow design: empty-result checks and a **confidence threshold**
- **Switch**-based routing to category-specific branches
- **Generative AI** inside a flow (Run a prompt) for automatic replies
- Human-in-the-loop fallback for low-confidence predictions
 
---
 
## Possible Improvements
- Switch the trigger to *When a new email arrives* on a shared help-centre mailbox
- Create a **Dataverse ticket** or Planner task for the staff in each category
- Log every prediction (text, type and score) to Dataverse to monitor accuracy, and retrain on misclassified emails
- Add an approval step before the AI reply is sent for sensitive categories (for example Financial Aid)
 
---
 
## Tech Stack
**Power Automate** · **AI Builder** (custom text classification, prompts) · **Microsoft Dataverse** · **Outlook / Office 365** · **Power Fx / workflow expressions**
 
