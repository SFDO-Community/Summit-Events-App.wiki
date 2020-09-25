## Create a site subdomain
If your org does not already have a Salesforce “Site,” which is used to display public visual force pages, you will need to set up one. If your org has one set up, you may use the existing Site.

1. In Setup, go to User Interface -> Sites and Domains -> Sites.
2. Determine the name you want to use for the Site (it will be in the form of [site.force.com]) and click the “Check Availability” button to see whether or not it is available. Note: Each Site must be unique.
3. Click on the "Register My Salesforce Site Domain" button.

[Image Site Setup]

Once your domain has been registered continue:

1. Click the "New" button next to the site header.
2. Enter the following data in the form (label, name, and homepage can be adjust to whatever makes sense for your site):
    * Site Label: Summit Events
    * Site Name: Summit_Events
    * Active Site Home Page:
             * Select the magnifying glass look-up icon and in the dialog select "SummitEvents"
    * Leave all other settings at their defaults and text areas blank
3. Click "Save".
4. Upon save, you will see the Site under the Sites section. Under the Action column, click the "Activate" link (next to the site you just created).
5. In that same section, right-click on the Site URL link and copy the URL to your clipboard. You will need the Site URL in the next stage of post-installation set-up steps.

[image: Site Configuration]
[image: Site URL Capture]


## Set Custom Settings
Since each installation can have a different site URL, we need to define that URL for the event application to use as its root web presence. This is used for feed URLs, allowing external sites to access it, among other things.

1. In Setup go to User Custom Code -> Custom Settings.
2. Click on the "Manage" link for the custom setting "Summit Events Settings".
3. Click "New" button just before the "Default Organization Level Value." NOTE: There are two "New" buttons on the page, which can be confusing. You will know you are on the wrong one if you are asked to assign a user or a profile. You will know you are on the right one if you only need to enter the URL in the following step.
4. Use the URL you copied from the “Create a site record” section (step 5 above) and enter it into the Community Base URL field.
5. Click the "Save" button.

Once you hit "Save" the "New" button will be replaced with "Edit." (You will need to click the Edit button to make future adjustments to this setting.)

[image: Custom Settings 1]
[image: Custom Settings 2]
[image: Custom Settings 3]


## Set Sharing Rules
Salesforce Winter '20 and Spring '20 releases severely limited Guest User access to objects to ensure security. The Summit Events application requires the Guest User profile used by the event registrant to be able to read and upsert to the solution’s custom objects. To comply with these new security requirements, we need to create a sharing rule. Code has also been adjusted to allow for the required upserts. The following instructions will help you set up the required sharing rule. Unfortunately, we are not able to automate these steps yet due to limitations in SFDX.

### Set Sharing Object Access

1.  Type "Sharing" in the quick-find box in Setup and click on "Sharing Settings".

2.  Click "Edit" to expose sharing option settings for editing

3.  In the "Manage sharing settings for:" picklist choose "Summit Events"

4.  Make sure the Summit Events object is "Public Read/Write" in the "Organization-Wide Defaults". Edit if needed.

5.  Under the "Sharing Rules" header click the "New" button in the "Summit Events Sharing Rules" section.

6.  Label your rule "Guest User Read Access" with rule name "Guest_User_Read_Access"

7.  Set the radio button for "Rule Type" to "Guest user access, based on criteria"

8.  Set "Criteria" to Field = Event Name, Operator = "not equal to", Value = null (type the word 'null' for the value)

9.  Share with can only be set to "Summit Events Site Guest User"

10. Set Access Level to "Read Only"

11. Click "Save"

### Apply Permission Sets
There are two permission sets tracked in this application. These permission sets can be applied

**Summit Events Admin:** Apply to admin users that need to create and maintain events.

**Summit Events Registrant:** Needs to be applied to the Guest User of your site for public access to registration forms.

#### Apply Summit Events Registrant permission set to the Guest User of your site

1. Go to Sites in Setup

2. Click on the "Site Label" of the site that you Summit Events to be active in.

3. Click on the "Public Access Settings" button at the top of the site definition page.

4. On the site details page click on the "Assigned Users" button.

5. On the user list find your guest user and click on the name of that user.

6. Go to Permission Set Assignment and assign "Summit Events Registrant" permission set.

Congrats! At this point you should have a functioning Summit Events Package.