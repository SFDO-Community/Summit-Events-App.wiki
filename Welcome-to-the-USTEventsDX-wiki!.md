# THIS WIKI IS UNDER CONSTRUCTION AT THIS TIME.

## Getting Started for Admins and Developers!

If you've made it this far then you've successfully installed the USTEvents app in a developer scratch org using the information located [here](https://github.com/tcdahlberg/USTEventsDX/blob/master/docs/scatch-org-creation.md). Congrats!<br><br>
Now that you've got everything setup let's walk you through how to interact with the App based on the sample data that was included as part of the install using your scratch org.

### The Story
John Snow is aiming to become a first generation high school graduate. John's counselor, Maria, has encouraged him to seek out opportunities at local colleges by registering and attending events aimed at High School seniors. John begins his search at the University of St. Thomas. John finds an event taking place this week. As he completes the registration process he sees that the University is offering attendees a free lunch. He is also offered the option of speaking with a counselor. And to make things even sweeter - he gets free ice cream if he does! What does he do? He signs up for both! Duh! After submitting his Registration, John receives a confirmation email along with event details as well as a link to save the event to his personal calendar. John also notices a link to a free parking pass and a link to cancel his registration should anything come up. "Well that was easy!", John says outloud! The next day at school John tells his counselor that he's registered for the event at UST and she makes a point to jot that down in Salesforce.

### Finding the Event
1. Run the command `cci org brower <org_name>`. This command will open up your scratch org in a browser.<br>
**Note:** <org_name> is the name of the scratch org you created as part of the [Spinning Up A Scratch Dev Org](https://github.com/tcdahlberg/USTEventsDX/blob/master/docs/scatch-org-creation.md#spinning-up-a-scratch-dev-org) process<br>
2. Go to Setup --> User Interface --> Sites. 
2. Click on the Site URL to open the UST Events Calendar.
3. Select 'High School Senior' from the "Select who you are to see events that are curated for you" dropdown.
4. Notice that a "Test Event" is shown on the Calendar. Click on this Event.

### Registering for the Event & Signing up for a Free Lunch (Oh and Ice Cream)!

5. Fill out the Registration Information. Be sure to use an active email address as this will come into play a little later. 
6. Click the Next button.
7. Select the 'Demo Appointment 3 - Free Lunch' and click Add Appointment.
8. Click the Next button.
9. Click the Submit Registration button.

### Event Registration Email is Received
10. 