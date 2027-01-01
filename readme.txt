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

=============== 2025011400 (X.X.0002) :

Security: the block configuration is now decoded with unserialize_object(), so that no other class than stdClass can be
instantiated from the stored data.
Fix: the >, <, >= and <= operators stopped on an error. They now compare the user value to the configured value. The != operator
now works in the second rule, and the text formats are stored.

=============== 2025011400 (X.X.0003) :

Coding style: phpcs and phpmd fixes (docblocks, short arrays, language strings order, unused variables...). No
functional change.

=============== 2025011400 (X.X.0004) :

Coding style: multi-line calls, class braces, control structures and switch cases now follow the PSR12 rules. No
functional change.
