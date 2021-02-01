# Introduction
Easy Renewals is a process which allows an angler to renew their licence quickly

# Flow

## Start
To enter the easy renewals flow, in the GAFL web app, the angler can hit `/renew/{referenceNumber}` the referenceNumber being the last 6 digits of their licence number. This redirects to `/buy/renew/identify`. Or you can navigate directly to `/buy/renew/identify` which will not populate the licence number. When landing on this page the angler is asked to confirm your date of birth and postcode. If their details are not found, an error on this page will be shown.

[[images/easy-renewals/easy-renewals-start.png]]

## Check the licence details
If the details are found, the angler is taken to the 'Check the licence details' screen. They are able to change the licence type, start date and disability concession.

### Invalid details
 - If the licence is still valid, a message is displayed saying that the angler is renewing this licence too early.
 - If the licence is 1 or 8 days, a message is displayed stating the licence cannot be renewed. At present only 12 month licences can be renewed
 - If the licence is way beyond the renewal period a message is displayed stating the renewal has expired. The angler is asked to buy another licence.


## Check your contact details
The next screen is the 'Check your contact details' page. It asks the angler to confirm their details. They can be updated if they have been changed.

## Conditions, payment and confirmation
The angler is then shown the licence conditions page. They can then proceed to payment and get a confirmation.
