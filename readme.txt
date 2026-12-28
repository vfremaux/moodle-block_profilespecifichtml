This very simple block allows a more flexible possibility in 
outputing HTML content to users in a course. 

The bloc allows outputing distinct content for cateogies of 
users matching or not matching a custom profile attribute. 

The bloc has a "match all" case being printed first, if defined.

Version
#######################
Moodle 2.x

Installation
#######################

Trivial bloc install. Take the package and drop it within your
<moodleroot>/blocks directory, then 
browse to Notifications in admin menu.

=============== 2025011400 (X.X.0001) :

Coding style: the PSR12 operator spacing rules are now disabled at the top of the PHP files, as string concatenations are
written without spaces. No functional change.
Coding style: the header docblock of the PHP files is now followed by a single blank line.
Coding style: useless MOODLE_INTERNAL checks are removed from the PHP files that only declare a class.
