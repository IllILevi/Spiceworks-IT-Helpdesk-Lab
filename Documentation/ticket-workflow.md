# Normal Resolution Workflow

This is the main dashboard where it lists all the current tickets that are open. In this example, all three tickets have been assigned to the imaginary IT support technician, Levi Jackson. 
<img width="1000" height="500" alt="Screenshot 2026-12-23 113415" src="https://github.com/user-attachments/assets/7a3b0e08-66b5-49a8-8b96-92f9ebce1a8f" />

Upon opening one of the tickets we can see the description for more details on the issue the user is having, however sometimes the description isn't as detailed as we would like it to be, so often times it can be a good idea to reach out to the user for more clarification. Back to our example, we can see that after troubleshooting, the IT support technician believes they have identified and solved the issue and follows up with the user to confirm if that is the case. After confirmation by the user, Levi Jackson makes an internal note to the team, documenting the solution and closes the ticket. 
<img width="1917" height="967" alt="spiceworks_ticket_resolution" src="https://github.com/user-attachments/assets/64dfdcbb-94b6-4102-b5dc-f054fa245488" />





# Escalation Workflow

Since Spiceworks doesn't have a native escalation function, I created a ticket rule that anytime the word "database" is mentioned in the description or summary of the ticket, it automatically escalates it to Joe Smith, our imaginary database administrator.
<img width="1917" height="962" alt="ticket_rule" src="https://github.com/user-attachments/assets/c0378f5b-e44c-4081-ac51-4e201c8e56cc" />



so when someone puts in a ticket like the one below:
<img width="752" height="856" alt="making_Ticket" src="https://github.com/user-attachments/assets/8f70e289-4984-4478-8920-6ef544236287" />

We can see it becomes automatically assigned to Joe Smith
<img width="1827" height="192" alt="automatic_assign_toJsmith" src="https://github.com/user-attachments/assets/6fa85286-0706-4ebd-9f80-b5950c6fbe46" />

