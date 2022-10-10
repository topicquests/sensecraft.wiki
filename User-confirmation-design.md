# User validation design

## Use cases

1. Registration
   1. user registers
      * They cannot login until registered; they just get told "please check your email to confirm your account".
   2. user gets an email to confirm with a (temporary) magic link
   3. User clicks on email link and gets confirmed and auto-logged-in, temporary welcome message
   4. If link is expired, they get an offer to send a new link (special screen)
2. I forgot my Password
   1. user gives email, asks for a new login link
   2. If user exists, magic link gets sent.
   3. User clicks on link, gets auto-logged-in to the password change page
      1. Does not require earlier password.
   4. If link expired, give an offer to resend link
3. Registration post-hoc
   1. unconfirmed user logs in, they get a modal dialog with "please check your email for confirmation link" (+resend button)



## Database changes

Member table:

 *  confirmed: bool (F)
 *  last_login: timestamp
 *  last_login_email_sent: timestamp

Email server params will be in new server_data table. Also server URL and templates.
Question: How to populate the table? I don't think migrations are exactly the right way.
Do we want to have continued access to the default (so we can revert?)
Do we want to upgrade when the default changes (but not when an edit was made)?
Do we want a preference cascade?
(Tempted to use database vars and a reset function. Ah, interesting.)

Db functions: 

1. ask for a magic link email (bool: confirm vs reset pass) (->send, return whether too soon)
   1. JWT token will have user email and time of emission
      * Note: are we really sending a different token in the two cases? We allow login in both cases.
   2. the user email, name and token will be sent to dispatcher via NOTIFY
      * The dispatcher will first set the variable that the email will be sent.
      * The dispatcher sends the email with nodemailer
      * In case of error, clear that variable. The dispatcher may know to try again after some time. (in-memory)
      * failure case: fails email, fails to send the variable. User must be able to ask for a re-send.
2. check a magic link token
   1. Sets confirmed if needed
   2. Sets last_login
   3. Returns normal login token to FE
3. Send a confirmation email to all users who never got one
   * dispatcher looks for all mail-less unconfirmed users and attempts sending mail at startup.

We do not monitor sending failures. (Except log in node server.)
Note: Mail packaging is out of scope. Make it part of admin ux.

Templates will also be in the settings table. Put it in a BSON.
