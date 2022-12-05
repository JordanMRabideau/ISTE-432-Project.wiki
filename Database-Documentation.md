## Following are the table descriptions and the data dictionaries for each table:

Table Name: society

This table is used to store information on the society that this project is built for. There will only ever be one society in this table.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **society\_id** | INT | primary | The database identifier for the society table. |
| **name** | VARCHAR(255) | - | The name of the society. |
| **member\_count** | INT | - | The total number of members in a society. |
| **auth1\_name** | VARCHAR(45) | - | The first form of sign in identification. |
| **auth2\_name** | VARCHAR(45) | - | The second form of sign in identification. |

Table Name: members

This table is used to store base information about members of a particular society as well as their sign in information.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **member\_id** | INT | primary | The database identifier for the members table. |
| **society\_id** | INT | primary, foreign | The database identifier for the society table. |
| **name** | VARCHAR(255) | - | The name of the member. |
| **admin** | ENUM('Y','N') | - | Check to mark a member as an admin. |
| **auth1** | VARCHAR(80) | - | The first form of sign in identification. |
| **auth2** | VARCHAR(80) | - | The second form of sign in identification. |

Table Name: campaigns

This table is used to store base information about created campaigns for a society as well as keep track of dates and vote counts of campaigns.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **campaign\_id** | INT | primary | The database identifier for the campaigns table. |
| **society\_id** | INT | primary, foreign | The database identifier for the society table. |
| **name** | VARCHAR(150) | - | The name of the campaign. |
| **start\_time** | DATETIME | - | The start time of the campaign. |
| **end\_time** | DATETIME | - | The end time of the campaign. |
| **vote\_count** | INT | - | The total number of votes in a campaign. |
| **active** | ENUM('Y','N') | - | Check to mark a campaign as an active campaign. |

Table Name: campaign\_voters

This table is used to connect members and campaigns together as many members may be in many campaigns. It includes information of when a members votes in a campaign, but not who they voted for as that would potentially be a breach in security/privacy.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **voter\_id** | INT | primary | The database identifier for the campaign\_voters table. |
| **campaign\_id** | INT | primary, foreign | The database identifier for the campaigns table. |
| **member\_id** | INT | primary, foreign | The database identifier for the members table. |
| **voted** | ENUM('Y','N') | - | Check to mark a member as having voted in a specific campaign. |
| **voted\_time** | DATETIME | - | A timestamp of when a member votes in a specific campaign. |

Table Name: ballot\_questions

This table is used to store information about the questions in a campaign as well as the configuration information for the questions.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **question\_id** | INT | primary | The database identifier for the ballot\_questions table. |
| **campaign\_id** | INT | primary, foreign | The database identifier for the campaigns table. |
| **question** | LONGTEXT | - | The text of the question being asked. |
| **maximum\_selections** | INT | - | The maximum allowed choices that can be selected for a specific question. |
| **question\_placement** | INT | - | The spot that the question is in order (i.e. 1 for first spot or 2 for second). |

Table Name: choices

This table is used to store information about choices to questions for a specific campaign. This includes the information used in the details page for each candidate/choice.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **response\_id** | INT | primary | The database identifier for the choices table. |
| **question\_id** | INT | primary, foreign | The database identifier for the ballot\_questions table. |
| **campaign\_id** | INT | primary, foreign | The database identifier for the campaigns table. |
| **name** | VARCHAR(255) | - | The name of a candidate or text of the choice. |
| **title** | VARCHAR(45) | - | The title of the candidate if applicable. |
| **bio** | LONGTEXT | - | The biography or written details for a choice. |
| **image\_filepath** | VARCHAR(255) | - | The filepath of the bio image used for the candidate/choice. |
| **vote\_count** | INT | - | The total number of votes that a choice receives in a campaign. |
| **question\_placement** | INT | - | The spot that the choice is in order (i.e. 1 for first spot or 2 for second). |

Table Name: ballots

This table is used to record information about ballots submitted for a specific campaign. While this table stores information about the submitted ballot, it does not tie it to a member for security/privacy reasons.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **ballot\_id** | INT | primary | The database identifier for the ballots table. |
| **campaign\_id** | INT | primary, foreign | The database identifier for the campaigns table. |
| **time\_submitted** | DATETIME | - | The time and date that the ballot was submitted. |
| **ballot\_type** | ENUM('DIGITAL','PAPER') | - | Check to mark a ballot as being submitted via the portal (digital) or by manual upload (paper). |

Table Name: question\_selections

This table is used to store the selections per question for each ballot submitted for use in an audit. This table uses only the database ids for each selection in order to reduce data redundancy.

| **field name** | **field type** | **key(s)** | **description** |
| --- | --- | --- | --- |
| **question\_selection\_id** | INT | primary | The database identifier for the question\_selections table. |
| **campaign\_id** | INT | primary, foreign | The database identifier for the campaigns table. |
| **ballot\_id** | INT | primary, foreign | The database identifier for the ballots table. |
| **question\_id** | INT | - | The database identifier for the ballot\_questions table. |
| **response\_id** | INT | - | The database identifier for the choices table. |