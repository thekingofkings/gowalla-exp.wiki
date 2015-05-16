# Overview of various Java Classes

In this page, I gave a general description of the implementation structure.


## *probRela/Record.java*

This class instantiates one **check-in** objects. Each *Record* object has the following fields: userID, time (strng), timestamp (long), latitude, longitude, location ID.

**Instance Method"":

1. Constructor use one line of the raw file.
2. Various getter/setter
3. *distanceTo()* gives the distance between any two records.



## *probRela/User.java* 

Instantiate an *User* object with their *userID* field, and check-ins stored in the *records* field.

**Instance Method**:

1. With raw data, we initialize one user with their first record, and then keep using *feedRecord()* to add all the check-ins of this user.
2. After we pre-processed the raw data, User can be initialized with their ID.
3. *locationWeight(Record rt)* return the user's visiting probability at the given location.

**Class Method**:

1. *addAllUser()* initialize all users in the static field *allUserSet*.
2. *findFrequentUserTopK()* initialize the top K users with the most check-ins. These users are stored in the class field *frquentUserSet*.

