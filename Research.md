In this section, you can find the topics given to be researched in accordance with the course content and explanations on these topics.

##  Git as a version management system

What is git?
It is a system that allows you to keep every change you make while developing software step by step, you can easily see the changes made and even return quickly, it makes working with more than one person on a single project easier, and, in short, it provides significant benefits to software developers by facilitating version tracking.

> Every commit should be unique.

> Commits cannot be changed.

**Important commits**
* `init clone` In order to start doing staff in git, you should have use initiliaze your repo
* `git clone https://github.com/mirayiyidogan/swe_573.git` : it clones the related link repo to your local
* `git add` . :In oder to deploy your changes from your local repo to git, use this
* `git add "index.html"` : To stage a specific file
* `git add css` :  To stage an entire directory: 
* `git commit -m "Explanation"`: Add does writes things to repository, commit creates a commit obj and sticks labels on it(head and master)`
* `git branch -m main` : rename master branch
* `git branch dev` : create new branch 
* `git checkout dev` : switch dev branch
* `git log` : in order to check logs/commits for given branch
* `git status` :  in order to check status of commits for given branch
* `git push` : Send/push the changes to a remote repository
* `git pull` : A git pull is what you would do to bring a local branch up-to-date with its remote version, while also updating your other remote-tracking branches.


##  Wikidata

Wikidata is open central data-source storage that can be used and edited. And its actually free! It can be used by humans and also machines.

Wikidata Query Service is a interactive query editing, has a localized user interface. Use the data, create the query, send it and you have the result!


One of the [example](https://query.wikidata.org/#%23Candidates%20for%20the%20Dutch%20general%20election%20in%202017%0ASELECT%20%3Fitem%20%3FitemLabel%20%3Ftwitter%20%3FLinkedIN%20%3Fpolitieke_partij%20%3Fpolitieke_partijLabel%20%3Fpositie_op_lijst%0AWHERE%20%7B%0A%20%20%3Fitem%20p%3AP3602%20%3Fnode%20.%0A%20%20%20%20OPTIONAL%20%7B%20%3Fitem%20wdt%3AP2002%20%3Ftwitter%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fitem%20wdt%3AP2035%20%3FLinkedIN%20%7D%0A%20%20%20%20%3Fnode%20ps%3AP3602%20wd%3AQ16061881%20.%0A%20%20%20%20OPTIONAL%20%7B%20%3Fnode%20pq%3AP1545%20%3Fpositie_op_lijst%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fnode%20pq%3AP1268%20%3Fpolitieke_partij%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fnode%20pq%3AP2035%20%3FLinkedIN%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cnl%22%20%7D%0A%7D) of Free Wikidata Query Service if you want to check it out.]
