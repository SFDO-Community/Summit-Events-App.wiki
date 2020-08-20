Once Summit Events is installed many organizations want to display their event calendar on their website so the public can see the events they are offering.  Here is an [example](https://stthomas.edu/admissions/undergraduate/campus-visits/schedule/index.html) of what the event calendar looks like on a web page - you can accomplish the same thing by following the instructions below. 

**Salesforce Administrator Steps:**

1)  Create a CORS record in Salesforce.  This allows the calendar code running in the web browser to communicate with Salesforce on your web domain.

          * Go to Setup -> Security ->CORS
          * Click “New”
          * Enter the "Original URL Pattern" value for your domain - for example "https://*.crown.edu"
![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20Publish%20on%20website%20screenshot%206%20-%20CORS.png)
 
2) Get the "Feed URL" for your Salesforce org. You can get the Feed URL by going to any Summit Events record and looking at the "Event Instance Feed URL" field.
            Select everything before the "?" field (so in the example below the feed text is http://crown.force.com/services/apexrest/summit/summiteventsfeed )

![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20publish%20on%20website%20screenshot%205.png)  

3) Send the Feed URL and a link to this instruction page to the person who edits your web pages, as they will need this information to complete their setup steps.

**Web Page Editor Steps:**

1) Open your web page you want to add the Summit Events calendar to in a web editing tool

2) Open the [Summit Events calendar page code](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/force-app/main/default/pages/SummitEvents.page).
 
3) You will be copying 4 sections of code from the Summit Events calendar page code into your web page:

     a) Lines 15-27 of the code include the Styles and Scripts that make the calendar 

          * We recommend this code be added to the head of your web page 

![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20publish%20on%20website%20screenshot%201.png)

     b) Lines 40-42 of the code provide the functionality to Select an Audience on the calendar 

          * This code can go anyplace on the page after the the section above

![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20publish%20on%20website%20screenshot%202.png)

     c) Lines 48-52 of the code provide a 'hook' for Javascript to build the calendar on your web page
 
          * Place this code where you want the calendar to display on your web page (and after the code section above) 

![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20publish%20on%20website%20screenshot%203.png)

     d) Lines 56-221 of the code provide the styles and Javascript that connect the Summit Events information in 
        your Salesforce org to the calendar

          * Place this code on your web page after the code section above

          * Replace the "View URL" on line 67 with the Summit Events 'feed info' URL value that your Salesforce Administrator sent to you
            (see step #2 in the Salesforce Administrator section above for details).  
                + Make sure you place the feed URL between the single quotes and remove the brackets.

![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20publish%20on%20website%20screenshot%204.png)
          
          
4) Save and publish your web page after completing the steps listed above, and view to verify the page is now displaying your Summit Events calendar and any events you have created in Summit Events.