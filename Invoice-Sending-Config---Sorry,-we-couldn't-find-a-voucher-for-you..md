This is in scope of supplier onboarding and occurs rarely in case the onboarding workflow got stuck.

**Required input data for troubleshooting: supplierId, customerId **

Get supplierId via userId and user supplier association or find supplier by company name.

Get customerId via company name of company that was onboarding the supplier.

**Assessment Steps**

* Assign yourself to the supplier in question

* Open Invoice / Configuration menu item

* Verify "Sorry, we couldn't find a voucher for you." is displaying there

*Voucher is not displayed*

* ssh to prod env, login to mysql console

* Verify no Voucher in db

```
select * from `einvoice-send`.Voucher where supplierId = '{{supplierId}}' and customerId = '{{customerId}}';
```

Expectation: 0 results

* Verify campaignContact hasn't been udpated with supplierId

```
select * from onboarding.CampaignContact cc join onboarding.Campaign c on (cc.campaignId = c.id AND c.customerId = '{{customerId}}') where cc.supplierId = '{{supplierId}}';
```
Expectation is: Empty Set

* Verify campaignContact does carry the user and status is "registered"
```
select * from onboarding.CampaignContact cc join onboarding.Campaign c on (cc.campaignId = c.id AND c.customerId = '{{customerId}}') where cc.userId = '{{userId}}';
```
Expectation: 1 record found and status is "registered" 
Note id of this record as campaignContactId, we need it later.

If this produced an empty set and the campaign was not anonymous, the user did onboard with different email than it was expected in campaignContact.
You can still try finding the campaignContact by companyName.
E.g. 
```
 select c.customerId, cc.id, cc.companyName, cc.contactFirstName, cc.contactLastName from onboarding.CampaignContact cc join onboarding.Campaign c on (cc.campaignId = c.id)  where cc.companyName like '%{{some expected part of supplier company name}}%';
```
Here you need to be careful as company name is a non exact match and multiple rows can be returned. Also there could be campaigns by different customers, so you might need to choose correct one.
Now we pick the correct result row and note campaignContactId, then we use that to get more knowledge about this contact:
```
select c.campaignId, c.customerId, c.invitationCode as CampaignInvitationCode, cc.*  from onboarding.CampaignContact cc join onboarding.Campaign c on (c.id = cc.campaignId) where cc.id = {{campaignContactId}};
```
If CampaignInvitationCode == NULL -> targeted campaign
ELSE anonymous campaign

IF targetedCampaign, find invitation with matching code:
``` 
select * from user.UserOnboardData where invitationCode = '{{invitationCode from last step}}'; 
```
Expect: find one row with user info, note userId.
If in this record userId is NULL, it means user was never associated with invitation. -> ESCALATE


* Verify the user is in status "registered"

```
select * from user.User where id = '{{userId}}';
```

Expectation: 1 record, status "registered".

*Now we can be sure that user.user.updated event for status registered wasn't properly processed by onboarding*

* Check whether event was received, open kibana

* search for
```
tag:onboarding AND "{{userId}}"
```

IF you see processing user.updated event, user {{userId]], status registered
-> user update was processed

IF not, event wasn't received and need to be re-emitted, see further below

Look for following queries:

I) Executing (default): UPDATE `CampaignContact` SET `supplierId`='{{supplierId}}',`status`='needsVoucher' WHERE `status` IN ('loaded', 'registered') AND `userId` = '{{userId}}' AND `supplierId` IS NULL

II) Executing (default): UPDATE `CampaignContact` SET `status`='registered',`userId`='{{userId}}' WHERE `invitationCode` = '{{invitationCode}}' AND `status` = 'loaded'

If I) was executed BEFORE II) then there was a race condition preventing the workflow from moving on with voucher generation: **FIX** re-execute I) (be sure to use correct values in WHERE !)

If II) was executed before, check for errors after execution


**Re-emitting user.user.updated event**

* call REST api (via browser) to get the user JSON
```
https://businessnetwork.opuscapita.com/user/api/users/{{userId}}
```

Expectation: user record as JSON response 

* go to rabbitmq management, select Queues, then onboarding/user.user.updated

* click Publish Message (we are replaying the missed event now)

* enter Properties content_type = application/json

* enter JSON from above REST api call as payload

* Press Publish Message button

Expectation: onboarding will process event and then generate voucher.

Confirm like above with inspecting logs via kibana