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
  confirmed: bool (F)
  last_login: timestamp
  last_login_email_sent: timestamp

Email server params will be in new server_data table.

Only two db functions: 

1. ask for a magic link email (bool: confirm vs reset pass) (->send, return whether too soon)
   1. JWT token will have user email and time of emission
   2. design 1: the user email, name and token will be sent to dispatcher via NOTIFY
   3. design 2: the dispatcher will initiate everything when user is created, will ask BE for token
      * Gain: token creation independent from insert
   4. in either case:
      * The dispatcher will first set the variable that the email will be sent.
      * The dispatcher sends the email with nodemailer
      * In case of error, clear that variable. The dispatcher may know to try again after some time. (in-memory)
      * failure case: fails email, fails to send the variable. User must be able to ask for a re-send.
   4. In either case, dispatcher looks for all mail-less unconfirmed users and attempts sending mail at startup.
2. check a magic link token
   1. Sets confirmed if needed
   2. Sets last_login
   3. Returns normal login token to FE


We do not monitor sending failures. (Except log in node server.)
Note: Mail packaging is out of scope. Make it part of admin ux.

Templates will also be in the settings table. Put it in a BSON.
