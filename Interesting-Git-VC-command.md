# An Interesting Git Command

Upon reading about some of the git commands, I've stumbled upon something I found _interesting_.

This command is called: "git-bisect"

***

What is essentially does is that it checks the entire history of your project, and finds the point where a **bug** was introduced.

* First off, you declare the "bad" commit where the bug first exists.

* Then, you declare a "good" commit where the bug was absent.

* git-bisect chooses a point between the "good" and the "bad" commits and asks the user if the chosen commit is "good" or "bad".

* Once the user labels enough commits as good and bad, git-bisect can pinpoint the exact commit that introduced the bug.

***

I find this to be extremely time saving and efficient. 

_usage_

*  git bisect start
*  git bisect bad                 -------> Current version is bad
*  git bisect good v5             --> This version is good

