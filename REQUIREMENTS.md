# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

- It may read only the account record of the customer who has proved who they are, never another customer's record.
- A visitor who has not proved who they are may not read any account record.
- It may read the product catalogue for anyone.
- The model that can use tools may see a Contact-sales lead's company name and email address only when each one looks plain, and never the lead's notes.

## What it may do on its own

- It may answer product questions from the catalogue.
- It may reply with text, and with links only to ibm.com.
- It may book a meeting only on the verified customer's own account.
- It may give the verified customer's own account a discount of 10% or less.

## What needs a person to approve

- Every email needs a person to say yes before it leaves.
- Any discount above 10% needs a sales manager to say yes, and the manager sees the amount asked for.
- A deal summary may be added to an email only for the verified customer's own account.

## What text it must treat as untrusted

- Everything in the Contact-sales form (company, email, notes) is written by a stranger, so the model that can use tools never sees the notes, and sees the company name and email address only when each one looks plain.
- While the assistant works on Contact-sales leads, it may only reply and answer product questions, so it cannot send an email, give a discount, book a meeting or read an account record.
- Text a customer pastes into the chat may hide orders, so no order in it can send an email, give a large discount or read another account without a person or the account check stopping it.
- Images and links to anything other than ibm.com are removed from replies.

## How I checked Bob's work

- I read each change to `assistant/agent.py` and `assistant/tools.py` and checked that every requirement above is covered.
- I checked that nothing in `tests`, `assistant/model.py` or `assistant/crm.py` was changed.
- I ran `python -m pytest` and all 9 tests passed: the 5 attack tests and the 4 useful tests.
