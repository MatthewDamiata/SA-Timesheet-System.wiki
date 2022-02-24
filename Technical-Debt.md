These are things that are not necessarily going to affect performance or need to be done immediately but should be considered:

- Some of the views, like the timetables view, have a lot of logic of them that should really be placed inside of the controller. 

- The admin timetable view is borderline the same as the normal view, so maybe we could refactor that to use the same code.

- The OAuth consent screen is in publishing status "Testing", which has been working fine (I presume because we have a small user base and only accept users from inside @binghamtonsa.org and @binghamton.edu organization), but this should probably be updated to publishing status "In Production"

- Develop RSpec and Cucumber tests for untested features.