# Overview

There are several API classes: Insert, Query, Delete, and Modify contained in the dbInterface.dart file.

Each class contains several methods to do what the class specifies for each applicable table.

For example, the new_user method in the Insert class inserts a new row into the UserAccount table, with values specified in a dictionary.

There are two sets of APIs, one given to users, to run on client devices, and one to run on an authentication server that does the real work with the database. This is to put a level of distance between users and the database to prevent exploits and bad insertions.

Client-level method names will be snake-cased.
Server-level method names are camel-cased.
***
# Classes and Methods

## Insert
- new_account(user_info)
    - the new_user method takes a user_info dictionary and passes it to the necessary system-level insert api.
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_video(video_info)
    - the new_video method takes a video_info dictionary and passes it to the necessary system-level insert api.
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_content_comment(comment_info)
    - this method takes a comment_info dictionary and passes it to the necessary system-level api.
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_video_comment(comment_info)
    - this method takes a comment_info dictionary and passes it to the necessary system-level api.
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_content(content_info)
    - takes a content_info dictionary and passes it to the necessary system-level api.
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- add_friends(friend_info)
    - takes a friend_info dictionary and passes it...
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_message(message_info)
    - takes a message_info dictionary and passes it...
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_message(message_info, link)
    - takes a message_info dictionary and a link to a picture or video sent in the chat
    - this method returns a simple string: "Inserted" if the insert is successful and exceptions if unsuccessful.
- new_community(community_info)
    - takes a community_info dictionary
- new_comm_message(message_info)
    - takes a message_info dictionary
- new_comm_message(message_info)
    - takes a message_info dictionary and a link to a picture or video sent in the chat
- new_event(event_info)
    - takes an event_info dictionary
## Query
- account_info(account_number)
    - returns a cursor object containing a single row of the UserAccount table associated with the specified account number
    - the cursor can be interacted with to retrieve specific values: cursor["Item"] and can be iterated with larger queried sets

- account_videos_date_desc(account_number, " DESC")
    - returns a cursor object containing one or more rows of the videos table associated with the specified account number
    - the list is organized by date from most recent to least recent, " DESC" is passed on to the sql query to order the videos descending

- account_videos_date_desc(account_number, "")
    - returns a cursor object containing one or more rows of the videos table associated with the specified account number
    - the list is organized by date from least recent to most recent, "" is passed on to the sql query to order the videos ascending

- 