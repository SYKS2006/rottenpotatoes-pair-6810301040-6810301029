**# Intent: find movies my child can watch, quickly**

**Author: Preme and Mon, for the customer proxy (a parent of an 8-year-old). Status: draft.**



**## Problem**

**A parent must open movies one by one to check each rating. The list is long, so choosing is slow.**



**## Proposed outcome**

**The parent picks one rating and sees only movies with that rating, newest first.**



**## Affected users and systems**

**Parents first, then every moviegoer. The movie catalog of Rotten Potatoes (Movie, Rating and**

**MovieCatalog from L2). There is no web page yet: the behaviour is checked through the domain classes.**



**## Constraints**

**Ratings are exactly G, PG, PG-13, R and NC-17. No login and no personal data.**

**Plain Java this week, no database.**



**## Open questions**

**What should the parent see when no movie has the chosen rating?**

**Should several ratings be selectable at once?**

