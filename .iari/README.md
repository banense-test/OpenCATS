Cuba Corp will begin using OpenCATS as its corporate applicant tracking system. This project takes over the maintenance of our fork: we will run it in production for our own hiring and evolve it from here.

**Why.** Cuba Corp has 1,200 employees across offices in Madrid, Barcelona and Valencia. We hire about 250 people a year and receive around 12,000 applications. Today that work lives in spreadsheets, shared mailboxes and CVs forwarded by email: nobody can tell where a candidate stands, CVs end up in personal inboxes, and we cannot honour a candidate who asks us to delete their data. We chose OpenCATS because it is open source, self-hosted, and covers the cycle from job posting to hire.

**Who uses it.**
- Recruiters (8, HR Talent team): all day, every day. They own job orders, pipelines and candidate communication. Primary users.
- Hiring managers (about 60 across departments): weekly. They review shortlisted candidates and give feedback. Low technical literacy.
- HR Director: sponsor. Owns the budget and the go-live decision.
- Data Protection Officer: must approve how candidate personal data is stored, retained and erased.
- IT Operations (3 people): host, back up and patch it. They are not PHP developers.
- Candidates: apply through the public careers page and never log in to the back office.

**How we will use it.** OpenCATS was built for staffing agencies that recruit for client companies. We are an in-house team: our "companies" are our own departments, and we never place candidates with third parties. The careers page will be public on the internet; everything else stays internal.

**Rules we will not bend.**
- Candidate data is personal data under GDPR. A candidate who was not hired is anonymised 24 months after their last application unless they renew consent. An erasure request is honoured within 30 days.
- Only recruiters and the hiring manager of a job order may open a candidate's CV for that job order.
- It runs on our own Linux servers with Docker and MariaDB. Candidate data never leaves the EU.
- IT Operations must be able to restore it from the nightly backup without a developer.

**Changes we already know we need**, once the existing system is understood and not before:
- Automated retention and erasure of candidate data, as stated above.
- Employee sign-in through our corporate directory (Microsoft Entra ID). Candidates keep applying without an account.
- An audit trail of who opened which CV.

**What worries us.** The careers page and CV uploads face the internet on a legacy codebase, and a leak of candidate CVs is the worst outcome we can have. Nobody on our team has maintained this code before.

**We go live when:**
- A recruiter can take a vacancy from posting to hire without a spreadsheet or an email.
- A hiring manager can review a shortlist and leave feedback after a 15-minute walkthrough and nothing more.
- HR can execute and verify an erasure request without IT.
- IT Operations can restore a full backup on a clean server in under 2 hours.

**Out of scope this cycle:** payroll, onboarding after the hire, and integration with job boards.
