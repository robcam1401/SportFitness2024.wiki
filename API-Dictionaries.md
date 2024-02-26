# Overview
The database API methods take a dictionary as an argument. Different methods require different dictionaries.

Dictionaries and their contents are described below.
***
# Dictionaries
Dictionaries are described by the object name, and a list of object arguments in the form of "Item" : "Datatype(max length/format)".

Arguments with already declared values are not to be changed.

Arguments with undeclared values must be changed with information to be inserted: dictionary["Item"] = "new_data".

Most datatype lengths, especially strings, are temporary and may require an increase in maximum size.

- user_info dictionary
    - "AccountNumber" : None
    - "Username" : 'str(15)'
    - "PasswordHash" : 'str(32)'
    - "Email" : 'str(25)'
    - "PhoneNumber" : 'int(37)'
    - "Fname" : 'str(15)'
    - "Minit" : 'char'
    - "Lname" : 'str(15)'
    - "UserDoB" : 'date(yyyy-mm-dd)'
    - int(37) in phone number refers to 37 bits, or 11 decimal places to account for all possible phone numbers with a country extension and area code.
    - AccountNumber is assigned by the database on insertion

- video_info dictionary
    - "VideoID" : None
    - "AccountNumber" : 'int(32)'
    - "Video Title" : 'str(100)'
    - "VidDescription" : 'str(255)'
    - "Category" : "str(15)"
    - "Views" : 0
    - VideoID is assigned by the database on insertion
    - Views is assigned 0 on insertion by default

- comment_info_template
    - "CommentID" : None
    - "AccountNumber" : 'int'
    - "CommentBody" : 'str'
    - "PostDate" : None
    - "VideoComment" : 'int'
    - "ContentComment" : 'int'
    - "ThreadParent" : 'int'
    - "Edited" : False

- message_info_template
    - "PairID" : 'int'
    - "MessageID" : None
    - "MessageBody" : 'str'
    - "SentStamp" : None
    - "SentUser" : 'int'

- friend_info_template
    - "PairID" : None
    - "User1ID" : 'int'
    - "User2ID" : 'int'

- friend_request_info_template
    - "RequestID" : None
    - "User1ID" : 'int'
    - "User2ID" : 'int'
    - "User1Accepted" : 'bool'
    - "User2Accepted" : 'bool'

- message_info_template
    - "PairID" : 'int'
    - "MessageID" : None
    - "MessageBody" : 'str'
    - "SentStamp" : None
    - "SentUser" : 'int'
    - "AttatchedLink" : None

- community_info_template
    - "CommunityID" : None
    - "CommName" : 'str'
    - "CommDescription" : 'str'
    - "CreatedUser" : 'int'

- community_messages_info_template
    - "CommunityID" : 'int'
    - "MessageID" : None
    - "MessageBody" : 'str'
    - "AttatchedLink" : 'str'
    - "SentStamp" : None,
    - "SentUser" : 'int'

- events_info_template
    - "EventID" : None
    - "EventName" : 'str'
    - "EventDesc" : 'str'
    - "PostTime" : None
    - "StartTime" : 'datetime'
    - "EventLocation" : 'str'
    - "PosterID" : 'int'
    - "Category" : 'str'
