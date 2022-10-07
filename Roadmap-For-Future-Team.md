## Machine Learning 

There are numerous NLP or social media analyses future teams can work on, here are just some examples. 

* Topic modeling, used a pre-trained LDA model to classify and assign each tweet a topic so the user can filter tweets by topic.

* Entity Recognition, give each tweet an entity tag then allow the user to filter by the entity.  For example, Spacy can generate the following output. Users can select ISRO and display tweets mentioning ISRO as an organization.

  ```
  The Mars Orbiter Mission PRODUCT
  MOM ORG
  Mangalyaan GPE
  Earth LOC
  5 November 2013 DATE
  the Indian Space Research Organisation ORG
  ISRO ORG
  Mars LOC
  24 September 2014 DATE
  India GPE
  first ORDINAL
  Mars LOC
  first ORDINAL
  $74 million MONEY
  ```

* Community detection, a simpest one just uses mentioned user in each tweet and generates a social network under a certain topic or keyword. 

## Backend Structure

* Scheduler, currently we used a background scheduler for each app to run analysis and stream-related jobs. The future team can migrate that to celery to have a better performance.
* Adding a database to the backend and storing analysis results in the database to make it thread-safe. Now we used a dictionary to simulate the database, but the future teams can migrate that to an SQLlight which is built in for Django to make it thread-safe.
* Having an admin page to let the admin check the status and control the module running in the backend. Django has an admin page built in, and the future teams can implement a feature there to allow admin control stream and sentiment result there. 
* Adding priority for tasks, so that the website supports users with different paid plans. Tasks are anything that needs to be run in the background, such as fetching new stream data and getting sentiment results. An easy way to do it is to have all the tasks added to a priority queue before being scheduled. Or have another schedule to schedule high-priority tasks.

## Alarm system  

* Send the user an email when triggered some event. For example, user1 can ask to be notified when tweets that have an entity of bitcoin have a surge of negative tweets.

## Bias Detection

* Evaluate the software for bias against marginalized groups. Construct a plan for counteracting this bias in the model.

