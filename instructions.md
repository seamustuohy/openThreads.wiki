The master branch currently revolves around the file openthreads.py. It was a single purpose (messy) build to accomplish the data scraping we needed so I will try to walk you through it here. 

I will cover a quick way to scrape a listserv, how to parse it with open-threads, The three profile data-sets that created when you parse a list-serv and finally how to export the data.

First you need to download a listserv as plain text and concatenate it into a file. The below shell alias script will do this for you if dropped into your .bashrc file. It will take the address of a mailman list-serv, and if the archive files are compressed and output a file called archive that contains the collected listserv. (You can go to other branches for python implementations of this scraper that automatically import the data, but it is easier to just use the script on master)

```bash
#==============================================
# Listserv grabber
#
# Usage: listserv <URL> <TYPE>
#
# Options
# TYPE [ txt | gz ] gz will download and unpack gzip bundled
# archives. Text will do the same for plain text archives.
#==============================================

alias listserv='time get_listserv'

get_listserv()
{
wget --no-directories --no-check-certificate --accept=.$2 -r -l1 $1
if [[ $2 == "gz" ]]; then
for file in *.gz ; do gzip -d $file; done
for file in *.txt; do cat $file >> archive; done
else
for file in *.txt; do cat $file >> archive; done
fi
echo "You spent ↓ ammount of time scraping that poor listservs site"
}

```

Parsing gender on the list requires a file called gender.py to use to generate name->gender pairings. I used the 2012 census gender data for our past work. I sadly, do not have a properly licensed dataset to add to this repo yet. The format for your file should be as below.

```python
# -*- coding: UTF-8 -*-
gender = { u'ÉDOUARD': 'male', u'FRANÇOIS': 'male'}
```

You need to create a folder called "parsables" in the root directory of the repository and download that file into it. This is the list that the program will use for guessing gender. Once you have the raw data you can get some volunteers to look through the list-serv, or ask around the community to find the gender of those that you missed.  

Before starting you will need the couchdb python package. It can be found at http://code.google.com/p/couchdb-python/

Then you will do the following in a python >2.5  instance to create a parsed listserv object.

```python
>> from openthreads import openThread
>> parsed = openThread("FILE_LOCATION", "Listserv Name", true) 
```

The true automatically parses the list-serv for you. If you leave it blank you can run custom parsers on it. 

The parsed data is contained in the profile objects.

 * self.profiles 
The user level profiles of all list-serv participants. They contain the following bits of data.

            'name': The name used in their e-mails
            'type': "participant" #literally just that string. 
            'list': The name of the list-serv #This was so we could smash lists up and still track participants across them
            'totalPosts': The total number of posts that they made
            'response': (number of reply's to others / total Messages send))
            'starter': (number of threads initiated / total number of messages)
            'control': # of replies / # threads started by participant
            'gender': Programs guess at user gender using the supplied dataset
            'entryTime': Date of the users first post
            'lastPost': Date of the users last post
            'messages': array of all replies by the user,
            'threads': number of threads initiated
            'timeSpent': Average time spent by user writing a message using 288 chars per minute (an rough average I found somewhere),
            'engagement': Average number of replies a user has per thread,
            'averageReplies': the average ammount of replies this individual gets per thread they start

 * self.msgProf
The message level profiles of every message. They contain the following bits of data.

            "msgID": The message ID
            "date":The date it was sent
            "threadID": The ID of the message that started the threaad this message is within ,
            "participantID": The name of the author of the message
            "msgType": Either "fwd", "new", or "reply"
            "minutes": time spent by user writing a message using 288 chars per minute
            'type':"message", #literally that string
            'list': The name of the list-serv #This was so we could smash lists up and still track participants across them
            "gender":A guess at the gender of the message author

 * self.threadProf
The thread level profiles of every thread. They contain the following bits of data.

            "ThreadID": The ID of the message that started the thread 
            "writingtime": The total time spent writing all messages in this thread according to the 228 avg char number above.
            "startTime": The time the first post was sent
            "endTime": The time the last post was sent.
            "calendartime":the difference between the start time of the thread and the last post on the thread
            "genderBalance": A dictionary with keys containing participant genders and values containing the number of participants of that gender.
            "messages": an array of The messages in the thread
            'type':"thread" #literally that string.
            'list':self.threadName
            "participants": Array containing the list of participants names.


We mostly used the user profiles in previous research. But, if you are interested in digging into how gender impacts the types of messages or the interactions within conversations the thread or message view will serve more of those needs. 

Now, to export the list-serv you can use either a couchDB server, which I have direct upload support for, or a straight json dump. I will use just the participant data as an example.

For CouchDB:

This line assumes you have a couchDB server at 192.168.1.20 with port 5984 open that is ready to accept connections. I have not set the database, so it will automatically create a listserv database. If you leave the data blank it will simply export the parsed messages without any of the profiles.

```python
>> parsed.couchDB(server="192.168.1.20", port="5984", data=parsed.profiles)
```

If you are running a couchdb server on localhost with the default port you can literally just run the following to populate it.

```python
>>parsed.couchDB(data=parsed.profiles)
```

To export a json dump you will run the following function.

```
>> parsed.jsonMaker("save", "FILE_NAME", self.profiles)
```

This will save the profiles into FILE_NAME.json in the core project directory. 

Example d3 visualizations can be found in the visualizations folder of the repo. You can use them to build your own visualization tools to look at the data you found.

s2e
