After you install Summit Events in your org there are some setup steps that you need do before you start using it:

1. Make sure you do the steps listed in the [Setting Up Summit Events after installing package](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/docs/set-up.md) instructions

2. Edit and Create Picklist Values

We deliver sample values for the picklist fields, but you will want to edit these fields to create your own values.  You can do this following the instructions here [how to edit and create picklist values](https://trailhead.salesforce.com/en/content/learn/modules/picklist_admin/picklist_admin_manage)

Here are the picklist fields that need to be edited:

Summit Events object
* Event Type
* Audience
* Event Sponsor
* Location Type
* Building 

Summit Events Instance object
* Category
* Location Type Override
* Building Override

Summit Events Appointment object
* Building

Summit Events Appointment Type object
* Appointment Category
* Appointment Type
* Auto Add Building

Summit Events Registration object
* Presentation Location
* Campus Tour Location
* Registrant Gender
* Registrant Pronouns
* Relationship to Institution
* Registrant Program Interest
* Presentation Location
* Campus Tour Location
* Participation Type



Other Customizations You Can Make:
* Template - customize the "General SLDS" template or create a custom template
* Search Layouts on each object
* Custom Views on each object
* If you need to change the display name of a field to better match your your organization works you can do that by following these instructions [How to change field label for managed package fields] (https://www.greytrix.com/blogs/salesforce/2017/10/06/how-to-rename-the-field-label-in-salesforce-for-managed-package/)
  + Example:  The "Ask Applicant Type" field on Summmit Events object could be renamed to "Ask Registrant Type" and the "Applicant Type" field on the Summit Events Registration object could be renamed to the "Registrant Type" field if your organization doesn't have applications but you want to categorize people registering for events.
* Add Record Types on objects such as "Summit Events Host" and Summit Events to provide custom page layouts and picklist values to users based on their departments or roles in the organization
  + Example - add custom Record Types of "Admissions" and "Advancement" on the Summit Events object 

Step 3 only applies if you are using record types. Record types are used to only display the fields and picklist values relevant to your department instead of displaying all fields

![Selecting a record type](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/1.2%20-%20Record%20type.png?raw=true)

   Optional: If you will only be using one record type, you can skip the step of selecting the record type each time by using these instructions to [set a default record type](https://help.salesforce.com/articleView?id=user_recordtype.htm&type=5).

* Add your custom parking pass for use with the "UG Parking Pass Link" on the the Summit Events Registration object 