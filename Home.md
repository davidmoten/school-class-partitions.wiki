# Partitioning a school year into classes 
When splitting a school year into classes we seek to:
* keep friends together where possible (students list top k preferences)
* maintain an even gender split
* avoid negative pairings of students with students
* avoid negative pairings of students and teachers
* have equal sized classes

# How hard a problem is this?
The first thing to point out is that inspecting all possible combinations of classes and optimizing some metric is NOT going to be practical. 

Suppose we have 100 students and we want to split them into 4 classes of 25 students. The total number of combinations is 100! / ( 4! 25!<sup>4</sup>) = 9 x 10<sup>63</sup>. Not enough time left in the life of the universe to enumerate those possibilities I'm afraid!



