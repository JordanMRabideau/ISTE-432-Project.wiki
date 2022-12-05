# Campaign Generator - Web Application
Designed and developed by: Jordan Rabideau, Ryan Beach, Steffen Barr<br>
Instructor: Stephen Zilora<br>
ISTE-432 Database Application Development<br>

## General Overview
The front end of this application allows for user interaction including but not limited to the following:

### Administration:
* The creation of a society
* The creation of members in a given society
* The creation of a campaign for a given society
* The implementation of questions for a given campaign
* The addition of candidates or choices for a given question
* The deployment, management, and modification of a given society or campaign
* The viewing of results or a subset of results of a given campaign

### Client / Voter:
* Selection of an active campaign
* Viewing and completing a campaign ballot
* Viewing candidate information

## In-depth Overview
Implementation and page-by-page descriptions.

### Implementation and languages:
HTML, CSS, JavaScript, jQuery: modal, csv, ui.

### Administration Pages:
* _Log In:_ Admin users can log in via the admin portal, provided they have been designated the admin role.
* _Manager:_ Users have the ability to view existing societies or create new ones. Similarly, existing campaigns can be viewed, managed, or toggled active/inactive. Users also have the ability to create new campaigns from here.
* _Campaign:_ The current results and start/end times of a given campaign can be viewed, as can the results of a range of ballots, designated by the ID of the ballots. Additionally, paper ballots can be submitted via CSV.
* _Society:_ Users can view the count of members currently a part of a given society, along with existing campaigns, their vote count, along with their results. Users can also modify a given campaign.
* _Create Campaign:_ This page allows for the creation of a campaign, the designation of start and end dates for the campaign, and the implementation of questions and choices/candidates with titles and descriptions for each.
* _Create Society:_ This page allows for the creation of a society, implementation of members via CSV, and designation of authentication types for users/voters to log in with.
* _Edit Campaign:_ This page allows the user to select a given campaign and modify elements such as the questions, choices, and start/end dates of the campaign.

### Client Pages:
* _Log In:_ Members can use their designated credentials to log in via this portal.
* _Campaign Selection:_ Members can view and select an active campaign that they have been designated as a voter in.
* _Ballot:_ This page loads the given campaign's ballot in list format for completion by the user. Upon submission, the user is prompted to confirm and made aware of under or lacking selection(s) as well as the affected question(s).
* _Candidate Info:_ This page will load all candidates in a given campaign with all available information about them in a single easy-to-read page.
* _Confirm:_ This confirmation page informs the user of their confirmation code, as well as allows them to return to campaign selection or log out of the application entirely.

Other assets include style sheets for all interfaces using CSS and images for candidates uploaded via the /assets/images directory found on the front end.