# Required Input
* registered email address

# Steps

Access DB, run query

`select * from auth.UserAuth where id = '<paste email here>';`

If empty result: user has not registered yet, ask for re-registration
Else
Write down verificationToken from result.

Go to mailjet / Stats / Detailed Report

Check whether email has been sent
e.g.
![Example from mailjet](Email-verification-not-received.PNG)

In the example the email bounced.
This requires manual sending of the verification code.

Take verificationToken from result and communciate to user via email using same address as above.
The full link for supplier to verify is 
`https://businessnetwork.opuscapita.com/auth/registration/register/verify/<email from above>?code=<code from db>`

Also make the supplier aware that they need to check their email configuration as they would not be able to receive any automated notifications from Business Network in case their email server is bouncing the traffic.





