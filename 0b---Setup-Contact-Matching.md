When a Summit Events Registration record is created several fields about the person registering are populated.   These values only exist in the Summit Events Registration object unless you select a Contact Matching Rule.  The Contact Matching Rule will check to see if a Contact record exists in Salesforce for this person.
* If the Contact Matching Rule finds a Contact record that matches the rule logic it matches this Contact with the Summit Events Registration record.
* If the Contact Matching Rule does not find a Contact record that matches the rule logic it will create a new Contact record and match this newly created Contact with the Summit Events Registration record.

There are three different Contact Matching Rules available in Summit Events.

Summit Matching Rule 1:
* Matching Rule logic - First 3 chars of First Name/Pref first name, Last Name, Birthdate => Last Name, Email

Summit Matching Rule 2:
* Matching Rule logic - Last Name/Previous last name, Class year, First name, Phone => Last Name, Class Year, First 3 chars of First name

Salesforce Duplicate Rule:
* Custom Matching Rule that allows organizations to create their own matching logic using a Salesforce Duplicate Rule

When a new Contact is created the following fields from the Summit Events Registration record are added to the Contact record:


