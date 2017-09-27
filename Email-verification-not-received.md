# Required access
* ssh access to andariel prod
* db access to prod mysql
* api access to mailjet

# Prerequisites
* registered email address
userid (= email used for registration)

Example:
some.one@t-online.de

# Steps 

1. Search for log message in kibana

1.1. open businessnetwork.opuscapita.com/kibana in your browser

1.2 login with your personal user (or ocadmin), requires admin role

1.3 enter user email (in double quotes) in search field, followed by ' AND "Mail sent to mailJet server"'
    Example:
    "angelika.alt@t-online.de" AND "Mail sent to mailJet server"

1.4 adjust search timeframe to reported incident timeframe, e.g. absolute and pick start date and end date
    If incident is fresh, relative last two days could be ok

1.5 Execute search
    Result should look like this
    Mail sent to mailJet server { Sent: 
   [ { Email: 'some.one@t-online.de',
       MessageID: '18014678194530635' } ] }
    If not, escalate ticket

1.6 Note MessageID from log

2. Check email status in mailjet, then use it to call mailjet api

2.1 open unix shell

2.2 read MJ_APIKEY_PUBLIC
    Enter your public api key

2.3 read MJ_APIKEY_PRIVATE

2.4 ID_MESSAGE=<enter ID from step 1.6>

2.5 curl -s --user "$MJ_APIKEY_PUBLIC:$MJ_APIKEY_PRIVATE" https://api.mailjet.com/v3/REST/message/$ID_MESSAGE | jq --raw-output ".Data[0].Status"
    if result is bounce, continue with 3
    if not, escalate

3.  Get the verificationToken from database

3.1 ssh to prod admin address 13.81.203.28, using agent forwarding (see [SSH access](OpusCapita/andariel-knowledgebase/wiki/SSH-to-andariel-platform)

3.2 ssh mysql

3.3 mysql -u <your db user> -p
    enter password

3.4 select verificationToken from auth.UserAuth where id = '<userId>';

3.5 Note the token

4. Inform user how to verify email

4.1 Send email to user, using *registered* email address (=userId) 
    Include the link user can use to register using the following URL
    ```https://businessnetwork.opuscapita.com/auth/registration/register/verify/<userId>?code=<code from db>```
    Example:
    https://businessnetwork.opuscapita.com/auth/registration/register/verify/angelika.alt@t-online.de?code=8948152
    

# Manual mailjet approach outline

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





