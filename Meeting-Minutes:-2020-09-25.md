# Group 5 Meeting Minutes

September 25, 2020 1:00pm on Discord

***Attendees***

* Elizabeth Reid - Chair
* Sean Warren
* Benjamin Camplin
* Laurence Craig Garcia
* Michael Coquet - Secretary

# Agenda

1. Go over everyone's experiences trying the Spotify API: any concerns?
2. Decide how to proceed: Good to go with Spotify? Any other APIs we need? Address scoping issue? How are we splitting up work for milestone 1?
3. Decide on chair/secretary, and possibly agenda for the next TA meeting.

# Notes

1. Experience with API: 
   - Found that using the audio_analysis call was going to be much too slow, so need to find a different way.
   - Also noticed some time out issues when multiple songs being analyzed. Did a screen share but didn't time out that time, but was also very slow.

2. Discussed various ways of potentially solving the issue if the API doesnt provide a search feature(searching by tempo, bars .....etc). 
   - Limiting the number of songs that we can search for
   - A seperate database to store audio analysis
   - perhaps the delay is just connecting to the API and not the API calls themselves, which wouldn't be a problem, 

3. Another potential issue/concern with the API key and secret, and how were going to allow the user to use this information securely

3. Decided to hold off on agenda items 2 & 3 until we explore the speed issues. We feel like there should be some other api call that allows the search by tempo(and others) feature. If it isn't going to work maybe find another API to use.

# Action Items

1. Expolore the API docs and exampls to find another way to search for audio properties

# Next Meeting

Next meeting is scheduled for Sunday September 27 at 1:00 pm.

**Meeting Adjourned 1:40 pm**

