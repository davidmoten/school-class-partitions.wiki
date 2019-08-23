# Partitioning a school year into classes 
When splitting a school year into classes we seek to:
* keep friends together where possible (students list top k preferences)
* maintain an even gender split
* avoid negative pairings of students with students
* avoid negative pairings of students and teachers
* have equal sized classes

# How hard a problem is this?
The first thing to point out is that inspecting all possible combinations of classes and optimizing some metric is NOT going to be practical. 

Suppose we have 100 students and we want to split them into 4 classes of 25 students. The total number of combinations is 100! / ( 4! 25!<sup>4</sup>) = 7 x 10<sup>55</sup>. Not enough time left in the life of the universe to enumerate those possibilities I'm afraid!

# Algorithm Approaches
A good discussion of this problem is at https://www.computer.org/csdl/journal/lt/2010/03/tlt2010030178/13rRUyY2917.

Let's try this heuristic. 

Suppose that every student identifies k friends in order of preference. Order all the students by descending *friend score* where *friend score* is the total of the points for the student when identified as a friend. If identified as preference 1 then the student is given k points, if preference 2 then the student is given k-1 points and so on.

Assign teachers T1, T2, .., Tm to the classes C1, C2, .., Cm

Randomize the students with the same *friend scores* then choose the first m students from the sorted list. Then for each remaining student on the list add the student to the class that maximizes the metric below.

&Sigma; &Sigma;



