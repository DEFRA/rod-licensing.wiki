# Introduction
Easy Renewals is a process which allows an angler to renew their licence quickly. They are informed that their licence will be expiring via an email or letter which is initiated from the Dynamics CRM.

# Flow

## Start
To enter the easy renewals flow, in the GAFL web app, the angler can hit `/renew/{referenceNumber}` the referenceNumber being the last 6 digits of their licence number. This redirects to `/buy/renew/identify` and prepopulates the licence number on the screen. Alternatively, you can navigate directly to `/buy/renew/identify` or `/renew` which will not populate the licence number. When landing on this page the angler is asked to confirm their date of birth and postcode. If their details are not found, an error on this page will be shown.

[[images/easy-renewals/easy-renewals-start.png]]

## Check the licence details
If the details are found, the angler is taken to the 'Check the licence details' screen. They are able to change the licence type, start date and disability concession.

### Invalid details
 - If the licence is still valid, a message is displayed saying that the angler is renewing this licence too early.
 - If the licence is 1 or 8 days, a message is displayed stating the licence cannot be renewed. At present only 12 month licences can be renewed
 - If the licence is way beyond the renewal period a message is displayed stating the renewal has expired. The angler is asked to buy another licence.


## Check your contact details
The next screen is the 'Check your contact details' page. It asks the angler to confirm their details. They can be updated if they have been changed.

## Digital licence
Some new screens have been added for digital licence. If a user has not already opted for a digital licence, they will be asked if they would like to go paperless. If the user opts to get an email or text confirmation, if we have their email or phone number, we will prepopulate these fields.

## Conditions, payment and confirmation
The angler is then shown the licence conditions page. They can then proceed to payment and get a confirmation. If a licence has been purchased using the easy renewals flow, the flag called defra_renewal is set to true on the permission.
