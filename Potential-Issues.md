# Current Approach

As of now, dominion-online is using the django-channels framework to manage two-way communications between the server and clients. Due to time constraints, our rules engine was re-written in javascript so that the game state could be computed on the front-end and passed between clients using django-channels as an intermediary. The idea is to have each client verify each other's moves so that cheating can be prevented. 

Unfortunately, this presents a huge security hole - because the entire state is stored on each client, it is possible to examine the browser process's memory in order to determine the entire state of the game (or even to change the state, giving unfair advantages to a player). It is necessary to have a third party (ie: the dominion server) which stores the entire game state, and which transmits the relevant portion of that state to each player when it is their turn.

To resolve this issue, we should integrate the original server-side logic so that each client is only able to view the cards they currently have access to, and can only submit valid actions when it is their turn. To start with, we can implement a prototype which implements the bare necessities for a session of dominion between 2-4 players.

