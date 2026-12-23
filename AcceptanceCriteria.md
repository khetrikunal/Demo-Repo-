Us-1: Sudent Registration
 Given The Student is on the registration page 
 when vaild details are entered
 then the system should create a new student account 
Us-2:Student Login 
  Given the student has a Registered account 
  When Correct Credentials are entered
  Then the satudent should be logged in successfully
Us-3:View Events 
    Given the student is logged in 
    When the events page is opended
    then a list of upcoming events should be displayed
Us-4:Event Registration 
    Given the student is logged in 
    When the student clicks on register for an event 
    Then the Participation Should be confirmed
Us-5: Add Event 
    Given the admin is kogged in 
    When event details are submitted
    Then the event should be added to the system
US-6:Approve Participation 
    Given a student has registered for an event
    when the admin Approvees the request
    then the Student status should change to approved 
