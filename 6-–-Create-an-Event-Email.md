# Create an Event Email
After creating an event, you can create event emails that will be sent out automatically on status changes in event registration.  
To create an event email from a Summit event, hover the cursor to the “Summit Event Emails” on the event page and click the new Summit  Event Email button. 
 
You can also scroll down to the bottom of the page and find the Summit Event Emails list that is related to the event and click the “New Summit Event Email” button. 
 
_Note: We recommend creating an event email. If you go to the Summit Event Emails object and create an event email, you will need to assign an existing event record to the Event field. If the value you input does not match with an existing record, an error will be triggered. But if you create an event email from the event, that field will be automatically filled in._

## Summit Event Email Detail (Information)
**Summit  Event Email Name**: An identification number of each event email. It is a standard Salesforce field and displays in a format of Email-{0000}. The system will automatically generate and assign a number to this field once an event email is created. No need for any user input and this field cannot be edited.

**Event**: The event name that the email is defined for. It is a lookup field that pulls the Event Label value from the Summit Event object. As mentioned above, the value must be matched with a record in the Summit Event object. When you hover the cursor over to the Event field on the View page, a mini page of the contact will show up. 
 
**Action Status**: The status setting of an event registration that you wish to have this email sent. 
This field has the following picklist values:
* Started 
* Requested
* Received
* Confirmed
* Ready
* Canceled
* Rescheduled
* Status
* -Inactive-

**Action Sub status**: Sub status setting of an event registration that you wish to have this email sent. Combines with Action Status if one is selected.
This field has the following picklist values:
* All appointments Confirmed
* Attended
* Attended – Incomplete
* Checked-in
* Declined
* No-show
* On Hold
* Pending Appointments
* Unavailable

**Email Subject**: The subject of the email.

**Email Content**: The content of the email. For advanced users, you can put the API names of the Salesforce fields so that the email content can be dynamic based on the registration information. 

**Org Email**: The email address that the email is sent from. You will need to put in a value that is in a valid email format

**BCC Email**: Blind carbon copy. If you enter multiple email addresses, you will use a comma to separate the email addresses. The text area allows value that has no more than 1000 characters. 

**Letterhead Name**: The name of the selected/assigned letterhead.

## System Information
**Letterhead HTML**: The letterhead of the email in which the content will be placed. The content should be HTML code.

**Org Email Id**: ID of the organizational email that allows for external sending out of Salesforce.

_Note: Other Salesforce products such as Pardot and Markting Cloud have much more emailing and engagement features._