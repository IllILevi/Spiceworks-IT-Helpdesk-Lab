# Normal Resolution Workflow

This is the main dashboard where it lists all the current tickets that are open. In this example, all three tickets have been assigned to the imaginary IT support technician, Levi Jackson. 
<img width="1000" height="500" alt="Screenshot 2026-12-23 113415" src="https://github.com/user-attachments/assets/7a3b0e08-66b5-49a8-8b96-92f9ebce1a8f" />

Opening a ticket provides additional information about the user's reported issue. When the initial description lacks sufficient detail, the assigned technician can contact the user to gather additional information before beginning troubleshooting. After troubleshooting, the IT support technician believes they have identified and solved the issue and follows up with the user to confirm if that is the case. After confirmation by the user, Levi Jackson makes an internal note to the team, documenting the solution and closes the ticket. 
<img width="1917" height="967" alt="spiceworks_ticket_resolution" src="https://github.com/user-attachments/assets/64dfdcbb-94b6-4102-b5dc-f054fa245488" />




# Escalation Workflow
Not every support request can be resolved by a Tier 1 Technician. Some incidents require specialized technical knowledge or administrative permissions.
In this scenario, Levi, our IT support technician, is assigned a ticket stating that an employee can't access the companies financial database. After some troubleshooting, seen in the internal notes, Levi determines that further investigation requires database administrative privileges outside the scope of Tier 1 support. Levi then escalates the ticket to John Smith, the database admin by reassigning the ticket.
<img width="1917" height="915" alt="InternalNoteEscalation" src="https://github.com/user-attachments/assets/aac5f824-9e30-4ac3-b95d-b53188290f25" />
In the screenshot below, we can see that Levi Jackson makes the internal note, stating their decision to escalate this to the database admin and changes the assignee to John Smith. Once the issue is resolved, Levi Jackson makes final internal note stating that the issue has been resolved, what the reason for the issue was, confirms that the user has access to the database now, and closes the ticket.
<img width="1907" height="916" alt="escalationIntoResolve" src="https://github.com/user-attachments/assets/555c88f0-5b9c-4a67-9b6c-375059901801" />


# Ticket Rules
In Spiceworks, we can create ticket rules to expedite the resolution of certain tickets. In this scenario, we set up a ticket rule that any ticket a user submits that has the category set to network we assign that ticket to our network administrator Alex Morgan.
<img width="1917" height="917" alt="IssueRouting" src="https://github.com/user-attachments/assets/69d25e3f-01e0-4880-bdff-71421aedafa9" />

So when a user submits a ticket like the one below:
<img width="742" height="852" alt="networkTicket" src="https://github.com/user-attachments/assets/46eeba6c-b6ed-4ab7-b436-2eb2c814d1be" />

It's becomes automatically assigned to Alex Morgan, our network admin.
<img width="1832" height="171" alt="TicketRUleASSIgned" src="https://github.com/user-attachments/assets/94132116-4119-4410-89cc-50c0eb87f143" />



