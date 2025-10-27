# laboratory7_part-2
Part 2 of Lab 7 for prog101.

19. Challenge exercise Save the weblog-analyzer project under a different name so that you
can develop a new version that performs a more extensive analysis of the available data.
For instance, it would be useful to know which days tend to be quieter than others, Are
there any seven-day cyclical patterns, for instance? In order to perform analysis of daily,
monthly, or yearly data, you will need to make some changes to the LogEntry class. This
already stores all the values from a single log line, but only the hour and minute values
are available via accessors. Add further methods that make the remaining fields available
in a similar way. Then add a range of additional analysis methods to the analyzer. 

19b.

20. Challenge exercise If you have completed the previous exercise, you could extend the
log-file format with additional numerical fields. For instance, servers commonly store a
numerical code that indicates whether an access was successful or not. The value 200 stands
for a successful access, 403 means that access to the document was forbidden, and 404 means
that the document could not be found. Have the analyzer provide information on the number
of successful and unsuccessful accesses. This exercise is likely to be very challenging,
as it will require you to make changes to every class in the project. 

20b.

21. In the lab-classes project that we have discussed in previous chapters, the LabClass
class includes a students field to maintain a collection of Student objects. Read through
the LabClass class in order to reinforce some of the concepts we have discussed in this
chapter. 

21b

22. The LabClass class enforces a limit to the number of students who may be enrolled in
a particular tutorial group. In view of this, do you think it would be more appropriate to
use a fixed-size array rather than a flexible- size collection for the students field? Give
reasons both for and against the alternatives. 

22b.

23. Rewrite the listAllFiles method in the MusicOrganizer class from music-organizer-v3
by using a for loop, rather than a for-each loop. 

23b.

24. Describe what the following static methods of the java.util.Arrays class do:
copyOfRange, binarySearch, fill, and sort. Where there are multiple versions of a method,
use one that operates on an integer array as the example.

24b.

25. Write some example code to use each of the methods mentioned in the previous exercise.
For the  binarySearch example, use the sort method to prepare the data in the array.

25b.
