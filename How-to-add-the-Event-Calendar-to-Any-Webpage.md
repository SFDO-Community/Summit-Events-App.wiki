Once you have Summit Events installed many organizations want to display their event calendar on their website so it looks like this https://stthomas.edu/admissions/undergraduate/campus-visits/schedule/index.html.  This is easy to do by following the instructions below. 

1) Open the web page you want to add the Summit Events calendar to a web editing tool

2) Open the[Summit Events calendar page code] (https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/force-app/main/default/pages/SummitEvents.page).
 
3) You will be copying 4 sections of code from the Summit Events calendar page code into your web page:

     a) Lines 15-27 of the code include the Styles and Scripts that make the calendar 
          * We recommend this code be added to the [head](https://html.com/tags/head/) of the web page 
![](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/images/Summit%20Events%20publish%20on%20website%20screenshot%201.png)

2) Lines 40-42 - Select an Audience (anyplace on the page that is after the section above


3) lines 48-52 - hook for javascript to build calendar (place on the page where you want the calendar to display)

4) lines 56-221 Styles and Javascript that connects Salesforce data to the full calendar


Replace the "View URL" on line 67 with the feed info from your org (place the feed URL between the single quotes and remove the brackets)



You can see the feed info from your org by going to any Summit Event record and looking at the "Event Instance Feed URL" field.  Select everything before the "?" field (so in the example below the feed text is  http://crown.force.com/services/apexrest/summit/summiteventsfeed )





Jim Hubert  | Founda