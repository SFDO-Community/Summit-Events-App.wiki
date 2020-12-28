Below are the objects, fields and logic being utilized in the Add to Calendar functionality.  The below captures all of the different options for adding to the calendar and intended for use in a transactional email as the date/time are Instance specific.

Calendar Location | Salesforce Object | Salesforce Field | Logic
|--------|------------|-----------------|------------
Subject | Summit Event | Event Name | If Instance Title is NOT BLANK, add the instance title: "Event Name - Instance Title"
Subject | Summit Event Instance | Instance Title | 
Location | Summit Event | Location Title | 
Location | Summit Event Instance | Location Title Override | 
Location | Summit Event | Location Address | 
Location | Summit Event Instance | Location Address Override | 
Location | Summit Event | Building
Location | Summit Event Instance | Building Override 