User Acceptance Test for Story #1 - Employer - Job Offer Management:

Scenario 1: Creating a Job Offer
- Given that I am an employer logged into the system
- When I navigate to the "Create Job Offer" page
- Then I should be able to enter job details, application deadlines, and additional requirements
- And upon submission, the job offer should be saved in the system

Scenario 2: Managing Job Offers
- Given that I am an employer logged into the system
- When I access the "Manage Job Offers" section
- Then I should see a list of all the job offers I have created
- And I can review and select candidates who have applied for each job offer
- And I should be able to shortlist candidates for further consideration
- And I should have the option to schedule interviews with selected candidates

User Acceptance Test for Story #2 - Admin - User Profile Management:

Scenario 1: Creating a User Account
- Given that I am an admin logged into the system
- When I navigate to the "Create User Account" page
- Then I should be able to enter user details, such as name, contact information, and account settings
- And upon submission, the user account should be successfully created

Scenario 2: Editing User Information
- Given that I am an admin logged into the system
- When I access the "User Profile" section and select a user
- Then I should be able to view their information
- And I should have the option to edit and update their contact details or account settings
- And upon saving the changes, the user's information should be updated in the system

Scenario 3: Deleting a User Account
- Given that I am an admin logged into the system
- When I access the "User Profile" section and select a user
- Then I should have the option to delete the user account
- And upon confirmation, the user account should be permanently removed from the system

User Acceptance Test for Story #3 - Admin - Job and Application Tracking:

Scenario 1: Viewing Active Job Postings
- Given that I am an admin logged into the system
- When I navigate to the "Job Postings Dashboard"
- Then I should see a list of all active job postings
- And each posting should display relevant details like job title, employer name, and application deadline

Scenario 2: Accessing Application Details
- Given that I am an admin logged into the system
- When I select a specific job posting from the dashboard
- Then I should be able to view detailed information about each application for that job
- And I should have the ability to manage the application process and track candidate progress

User Acceptance Test for Story #4 - Student/Candidate - Job Search and Application:

Scenario 1: Creating a Candidate Profile
- Given that I am a student/candidate logged into the system
- When I navigate to the "Create Profile" page
- Then I should be able to enter my personal details and upload my resume
- And upon submission, my candidate profile should be successfully created in the system

Scenario 2: Browsing Job Offers
- Given that I am a student/candidate logged into the system
- When I access the "Job Offers" section
- Then I should see a list of all posted jobs
- And I should be able to browse and filter job offers based on my skills and interests

Scenario 3: Applying for a Job
- Given that I am a student/candidate logged into the system
- When I select a job offer from the list
- Then I should be able to view its details
- And I should have the option to apply for the job by submitting my resume
- And upon submission, I should receive a confirmation of my application

Scenario 4: Tracking Application Status
- Given that I am a student/candidate logged into the system
- When I navigate to the "My Applications" section
- Then I should be able to see the status of my job applications
- And the status should be updated in real-time as the employer reviews my application

User Acceptance Test for Story #5 - Job Seeker/Student - Message the Employer directly:

Scenario 1: Accessing Direct Message Feature
- Given that I am a job seeker/student logged into the system
- When I view a job offer
- Then I should have access to a "Message Employer" button or link

Scenario 2: Sending a Direct Message
- Given that I am a job seeker/student logged into the system
- When I click on the "Message Employer" button for a specific job offer
- Then I should be able to compose and send a private message to the employer
- And the message should be delivered to the employer's inbox

Scenario 3: Receiving Responses
- Given that I am a job seeker/student logged into the system
- When I send a direct message to an employer
- Then I should receive responses from the employer in my inbox
- And I should be able to continue the conversation through direct messaging