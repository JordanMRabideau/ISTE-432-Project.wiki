## Following are the table descriptions and the data dictionaries for each table:

Table Name: society
This table is used to store information on the society that this project is built for. There will only ever be one society in this table.
field name	field type	key(s)	description
society_id	INT	primary	The database identifier for the society table.
name	VARCHAR(255)	-	The name of the society.
member_count	INT	-	The total number of members in a society.
auth1_name	VARCHAR(45)	-	The first form of sign in identification.
auth2_name	VARCHAR(45)	-	The second form of sign in identification.
