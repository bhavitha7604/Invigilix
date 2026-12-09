INVIGILIX - FACULTY DUTY HANDOVER UPDATE

Added:
- Faculty duty handover page showing faculty who have no overlapping examination duty or timetable class.
- Direct transfer mode (duty is reassigned immediately).
- Approval request mode (recipient accepts or rejects; duty changes only after acceptance).
- Transfer audit history with sender, recipient, reason, method and status.
- Faculty completion confirmation.
- Completed/time-elapsed duties shown separately from active duties.
- SQLite migrations create the new transfer-history table and add completion fields automatically.

IMPORTANT DATABASE NOTE:
Keep your existing examination.db. This update intentionally does not include a database file.
When app.py starts, it creates the new transfer table and adds the required columns to the existing database.
Make a copy of examination.db before the first run as a precaution.

RUN:
1. Extract this ZIP.
2. Copy the included app.py and templates/faculty_dashboard.html into your existing project, preserving your existing examination.db.
3. From the project folder run: python -m pip install -r requirements.txt
4. Run: python app.py
5. Test with two faculty logins: submit a request from one account, then accept/reject from the other.

NOTES:
- Direct transfer is immediate and is recorded in transfer history.
- A transfer request does not reassign the duty until the receiving faculty accepts.
- A recipient is rechecked for timetable and duty conflicts at request time and again at acceptance.
- Existing admin and other templates are retained unchanged in this package.
