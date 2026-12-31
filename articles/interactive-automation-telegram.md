# Interactive Automation & Conversational Interfaces

*What belongs in a conversation with a business system?*

Elen Medem · MEDEM Innovation Lab

[Русская версия](interactive-automation-telegram.ru.md)

A shop assistant checking a customer's order needs three things: the current status, the next promised date and a way to ask fulfilment for help. Opening a reporting dashboard on a phone is a cumbersome way to get them. A short exchange in a familiar messenger could do the job before the customer leaves the counter.

That is a useful starting point for conversational design. Pick a question people repeatedly ask one another. Find out who knows the answer, which system holds it and what the person asking is allowed to see. Then decide how much of the exchange belongs in the conversation.

## A menu can be a good conversation

For a weekly operations report, two choices may be enough: which account and which period? Buttons make those choices visible and leave little room for confusion. A free-text question can be a better fit for finding guidance in a handbook, where colleagues may describe the same problem in different words. A long reconciliation table is usually easier to inspect in a web workspace. The message can deliver the headline and a link that opens the right view.

These choices determine what the business gains. A staff member can answer a routine question independently. A specialist receives the cases that need judgement. The customer can get an answer during the original conversation.

## An answer, a request and a commitment

“Show my booking” asks for information. “Move my booking” asks the business to give up one slot and reserve another. The second exchange needs to show the proposed change, check availability and authority, and return a confirmation from the booking system. If somebody must authorise an exception, the user should be able to see that the request is pending and who will pick it up.

The Telegram Bot API connects commands and button selections to the business service. The service checks the account and permissions before returning a report or accepting an action. An event from that service can then notify the right person when something meaningful changes. Keeping the record with the system that owns the booking or order also makes the answer consistent across the messenger, the support desk and the web account.

## Where a messenger earns its place

A warehouse coordinator could follow a delayed handover. A service business could offer appointment changes. A department head could request an account-specific report during a site visit. Each has a different design question: who owns the next action, what constitutes a confirmed change, or which figures may appear on a phone?

A small pilot can start with one role, one recurring request and the person responsible for exceptions. Observe whether staff can finish that request and recognise when they need help. That tells the business which conversation is worth adding next.

**Further reading.** The MEDEM financial automation case illustrates role-specific workspaces. Its Telegram companion documents account and period selection, permission checks, reporting and notifications. The booking and warehouse examples above are possible applications. [Financial automation case](https://github.com/Medem-system/Medem-system/blob/main/projects/platform.md) · [Telegram design and evidence, published edition](https://github.com/Medem-system/Medem-system/blob/183d309a042c34b3d65c4abe5bfee7e7e3b6c35b/articles/interactive-automation-telegram.md)
