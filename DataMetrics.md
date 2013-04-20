## Data Structures

### Participant
* id
* total # of posts
* response metric - replies / total # 
* starter metric - threads started / total #
* conversation generator metric - threads started / average number of replies to thread (or total? not sure)
* control metric - # of replies / # threads started by participant
* time spent per email metric - words per email (given a words per minute count) avg, max, min
* time spent per thread metric - words per email thread aggregated for the thread
* gender
* type: active, passive, one time
* started participation in list (timestamp/date)
* message array
* thread array

### Message
* id
* time spent metric - words per email (given a words per minute count)
* message type: categorical (forward, question, reply, ...)
* start timedate
* end timedate
* gender of the sender
* sender type (active, passive, first time)
* topic/category: maybe something about the listserv topic generally? for when we compare lists.. tbd
* thread id
* participant id

### Thread
* id
* time spent metric - words per email (given a words per minute count): sum, avg, max, min
* thread type: information sharing, contentious, collaborative, ... [ not sure how we would characterize this]
* start timedate
* end timedate
* gender balance ( % male or a count of each gender?)
* participant balance (actives, passives, first timers)
* topic: maybe something about the listserv topic generally? for when we compare lists.. tbd
* message array 
* participant array



## Why is this metric important?

Sample Question: Who are the top posters?

### Activity Score
An activity score is determined by quantity of:
* Initiated conversations: this metric shows who is framing the conversations
    * Top Poster = 
* Responses: metric shows who is shaping the discussions
    * Quantity of posts: 
        * Top Poster: Dominating the conversation
        * Small: Start/add to conversation but allow community to guide discussion
    * Time taken to respond

### Influence Score
Influence is determined by: 
* Initiation dialogue: this metric shows the community interest and involvement in topics 
    * Quantity of posts
    * Time taken to respond
    * Ratio of initial poster vs others in thread
        * How does influence effect the willingness of less known posters to respond?
* Dialogue with new people: metric is a reflection to how the community reacts to growth and how accepting they are of new members. 

### Relation Score
Relation is determined by number of responses for:
* male->male
* female -> female
* male -> female
* female -> male
