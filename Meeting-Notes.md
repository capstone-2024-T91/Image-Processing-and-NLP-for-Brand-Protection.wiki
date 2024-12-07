# Project Meeting Notes and Updates

## February 6th: **Client Meeting**
- **Feature Engineering Discussion**: Reviewed last week’s work, shared screens, and discussed the notion documentation.
- **Client Feedback**:
  - Formal methods needed for analysis; graphs provide the big picture but are insufficient alone.
  - Preference for focusing exclusively on the **body of emails** (no recipient, sender, or metadata).
  - Suggested exploring **lexical features** and their correlation with phishing characteristics.
  - Shared insights from a previous project on URL analysis (domain extraction, URL length, etc.).
  - Acknowledged the sparsity of phishing emails and encouraged using spam emails for additional context.
  - Advised iterative development and underscored the project’s importance to companies.
- **Project Details**:
  - Discuss clustering phishing emails into categories; further clarification pending with colleagues.
  - Challenges:
    - Limited high-quality phishing datasets (e.g., Bell dataset unavailable).
    - Skewed dataset (5% phishing, 95% non-phishing) necessitates strategies to address class imbalance.
    - Discussed oversampling or dataset reduction for training, keeping real-world skewness in mind.
  - Action Items:
    - Prototype development postponed by a week due to midterms; target completion in two weeks.
    - Client to discuss code ownership, NDA requirements, and data extractor details with Miguel.

---

## February (Exact Date TBD): **Meeting Canceled**
- Client rescheduled; awaiting further updates.

---

## **Meeting with TA**:
- Discussed project progress and clarified any questions.
- Emphasized consistent **GitHub code pushes** for tracking.
- TA requested access to **documentation and project management tools** (Notion in use).

---

## March 14th: **Team Progress Meeting**
- **Project Update**:
  - Discussed implementing a **Chrome extension**:
    - Helps users classify emails as phishing or non-phishing.
    - Backend communicates with a hosted ML model.
  - Model performance improving; more successful phishing detection achieved.
- **Timeline and Presentation**:
  - Crafted a timeline with key milestones.
  - Discussed presentation content and planned start date for preparation.

---
## September 30th: **Team Progress Meeting**
- **Project Update**:
  - Discussed implementing a **Outlook extension** in addition to the chrome extension already made:
  - We will start working on NLP models and not just normal ML models
  - Talked about using LLMs aswell

--- 
## **Meeting with TA**:
- **Project Update**:
  - Discussed testing of different components
  - Talked about adding more unit tests to the nodel and UI to make sure everything works
  - TA said everything is good and we should continue wiht our testing framework

---
## November 27th: **Team Progress Meeting**
- **Project Update**:
  - Shared progress with prof
  - Discussed adding accuracy measure to each return of the model
  - Talked about our server and where it should be hosted
  - Talked about fine tuning the model with user feedback, but that comes with saving the email for our model to use, which might create some legal issues.
  - Cleared up what the final presentation should look like and what we would be graded on
  - Talked about adding diagnostics for more data about how the model functions

