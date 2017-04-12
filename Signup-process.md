# Option 1

* A user goes to the site and registers and activates, they can do profile things like their name,password and can make a new space which is a draft or unapproved space.
* That can be approved by HSF member organisations some how manually
* Then once they're an active space, that user can invite new users by entering their email
* Which sends out an invite which gets auto approved and attached to their space

OR 

* Someone can sign up them selves and apply to administer a space, which the space can then approve


# Option 2

* A user goes to the site and registers, which includes selecting a space they are associated with (if relevant).  
* If we have existing Representatives for the space, they will be notified of the registration.  Otherwise, if we have a contact email for the space, then the system will send them a curtesy email noting the registration with a way to flag if they disagree (perhaps just an email to the HSF)
* If the user stops at this point, they can do profile things like their name, password.  They can also maintain the info for their space and perhaps participate in surveys.
* Once the user is registered, they have two further options:
    * Apply to become an individual member - fill in the form, add payment info and then wait for manual approval
    * If the space they are associated with IS NOT already a Member Space, they can Apply for their space to become a Member Space - fill in form, add payment info, wait for manual approval.  This will cause their status to raised to Representative.
    * If the space they are associated with IS a Member Space, but has less than 2 representatives, they can apply to be an additional representative - this also triggers a manual approval step, but routed to the existing representative to approve
* Once manually approved by HSF member, then a payment mandate will be created (via gocardless)
* Once payment is received, the membership status will be updated - both of the individual and of their space (if applicable)


Here's one of the possible user journeys illustrated using https://www.websequencediagrams.com/

![](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgU2lnbi11cCBmb3IgZXhpc3Rpbmcgc3BhY2UsIG5vAAkKcmVwcmVzZW50YXRpdmVzCgpKb2UtPldlYjogZ29lcyB0byAvcwBGBgpXZWItPkpvZTogU2VydmVzIAASByBmb3JtIGluYy4gZW1haWwsIHBhc3N3b3JkLABtBiAob3B0aW9uYWwpAFULRW50ZXJzIGRldGFpbHMsIHNlbGVjdHMgYW4AgSMPCm5vdGUgcmlnaHQgb2YgAIEYBUNyZWF0ZXMgbmV3IHVzZXIgYWNjb3VudACBbAVKb2UAgScGU3BhY2Vjb250YWN0OiBFbWFpbHMgbm90aWZpY2F0aW9uIG9mADgLc3NvY2lhAIImBXdpdGggdGhlAHsHAIFqEW1lbWJlcnNoaXAAgTEHaW9uAIICBihpbmRpdmlkaWFsIE9SAIJuBgCBawxQaWNrcyAiQXBwbHkgdG8gYmVjb21lIGEgTQBOBSAAgS8FIgCCWxIAEwwAgm0FAIMgC0ZpbGxzIGkAfAYAghsUTWFya3MgSm9lIGFzIGhhdgCECQV0YXJ0ZWQgYXBwbACCBwhwcm9jZXNzAINgC0RpcgCDEQVKb2UgdG8gZ29jYXJkbGVzcyBERCBtYW5kYXRlIACEMAZHABMJOiBSZXF1ZXN0cwAaCQCBLQUAGAoAgj8PABkMADsRQ29tcGxldGVzAC4XUmVkAIEeB2JhY2sgdG8AhRAJYwA0BmlvbgCBbSgAKwdlZACBVAgAhgYLAIFLCQBMEwCGAxkAeQosAIR1BW5nAIMCBXdpbGwgbmVlZCB0byB3YWkAhTMGbWFudWFsIHJldmlldy9hcHByb3ZhbACGcwZBZG1pbjogTgCFOQVlcyBvZgCEeQwAgzoLCgAlBQCHPgdBdXRob3Jpc2UAg3kFJ3MAHA0AhAkgAIQODACBBwZlZACHewsAgH8Mc3VjY2Vzc2Z1bACEQw1ieQCIDQYAiDYGAIQVDFRyaWdnZXJzIHBheW1lbnQgY29sAIZBBwCEGg0AiQYFAFMXADQHAIVQIXZhbGlkAIcsByBhbmQgYSBSAIlrDQCBQRRKb2Ugb2YgYWN0aXZlADUIc3RhdHVzCgoK&s=default)

>
title Sign-up for existing space, no existing representatives
Joe->Web: goes to /sign-up
Web->Joe: Serves sign-up form inc. email, password, space (optional)
Joe->Web: Enters details, selects an existing space
note right of Web: Creates new user account for Joe
Web->Spacecontact: Emails notification of new user associating with the space
Web->Joe: Serves membership selection form (individial OR space)
Joe->Web: Picks "Apply to become a Member Space"
Web->Joe: Serves Member Space form
Joe->Web: Fills in form
note right of Web: Marks Joe as having started application process
Web->Joe: Directs Joe to gocardless DD mandate 
Joe->Gocardless: Requests mandate form
Gocardless->Joe: Serves mandate form
Joe->Gocardless: Completes form
Gocardless->Joe: Redirects back to sign-up completion
note right of Web: Marks Joe as having completed mandate
Joe->Web: Requests sign-up completion
Web->Joe: Serves sign-up completion, noting Joe will need to wait for manual review/approval
Web->Admin: Notifies of membership application
Admin->Web: Authorises Joe's application
note right of Web: Marks Joe as application approved
Web->Joe: Notifies of successful application by email
Web->Gocardless: Triggers payment collection
Gocardless->Web: Notifies of successful payment
note right of Web: Marks Joe as valid member and a Representative
Web->Joe: Notifies Joe of active member status

