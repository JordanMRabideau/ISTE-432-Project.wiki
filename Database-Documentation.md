## Following are the table descriptions and the data dictionaries for each table:


<p class=MsoNormal>Table Name: society<o:p></o:p></p>

<p class=MsoNormal>This table is used to store information on the society that
this project is built for. There will only ever be one society in this table.<o:p></o:p></p>



field name | field type | key(s) | description
-- | -- | -- | --
society_id | INT | primary | The database   identifier for the society table.
name | VARCHAR(255) | - | The name of   the society.
member_count | INT | - | The total   number of members in a society.
auth1_name | VARCHAR(45) | - | The first   form of sign in identification.
auth2_name | VARCHAR(45) | - | The second   form of sign in identification.



Table Name: members
This table is used to store base information about members of a particular society as well as their sign in information.
field name	field type	key(s)	description
member_id	INT	primary	The database identifier for the members table.
society_id	INT	primary, foreign	The database identifier for the society table.
name	VARCHAR(255)	-	The name of the member.
admin	ENUM(‘Y’,’N’)	-	Check to mark a member as an admin.
auth1	VARCHAR(80)	-	The first form of sign in identification.
auth2	VARCHAR(80)	-	The second form of sign in identification.

