# Testcases and Outcomes
## Login Page
### Entered correct email address and password
* User is logged into their email
* User is shown the inbox/compose page
### Entered wrong email address and/or password
* Information entered is cleared
* Pop-up informing of incorrect credentials
* RETRY

## Sign-up Page
### User creates a unique email address (w/ password) [assumed for now]
* Confirmation is shown
* User is logged into their email
### TBD - User chooses an email address that already exists
* TBD - Information entered is cleared
* TBD - Pop-up informing of already existing email address
* TBD - RETRY

## Send Email (Compose) Page
### User wants to send an email
* TBD - Identifiers (to/subject[optional?]/message[optional?]) fulfilled
* Email is sent
### TBD - User sends an email with incomplete or missing information
* TBD - Stops user from sending email if email address does not exists
* TBD - if no subject, replaces subject with [Default] instead
* TBD - if no message, replaces message with [Default] instead

## Inbox
### View all emails in a access-able fashion
* TBD - list of all emails displaced in a column (by sender and subject)
* TBD - click on an email to view its contents
### Search and sort emails by subject
* TBD - Sort all relevant emails when given a subject or email address
### Forwarding
* TBD - Able to forward email to another email address, if it exists

## Logout Button
### Logs out the user when clicked
* TBD - Brings user back to login page