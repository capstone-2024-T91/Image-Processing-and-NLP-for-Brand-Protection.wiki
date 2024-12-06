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