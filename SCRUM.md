## First meeting
The first step was to identify what user-stories were necessary to implement within the client of the mini-project. <br/>
Each of the identified user-story was added to the repositories as issues and divided into 3 sprints as milestones. 
##### Sprint Retrospective
After each sprint, the group members had a meeting where each of the completed user-stories where described by the contributor. <br/>
The meeting also contained an evaluation of the next sprint related to assigning members to planned user-stories and to see if new has been revealed.

## Sprint board (1th edition):

Sprint 1  | Sprint 2  | Sprint 3
  ---     |   ---     |   ---
[#1 Listen for connection](https://github.com/niiicolai/med3-miniproject-server/issues/1) | [#3 Command Handler](https://github.com/niiicolai/med3-miniproject-server/issues/3) | [#4 Join lobby](https://github.com/niiicolai/med3-miniproject-server/issues/4)
[#2 Close connection](https://github.com/niiicolai/med3-miniproject-server/issues/2) | None | [#5 Find lobby](https://github.com/niiicolai/med3-miniproject-server/issues/5)
None  | None | [#6 Create lobby](https://github.com/niiicolai/med3-miniproject-server/issues/6)
None  | None | [#7 Close lobby](https://github.com/niiicolai/med3-miniproject-server/issues/7)

#### Retrospective summary:
1. The close connection couldn't be completed without some functionality for reading an exit command. (Moved to sprint 3)
2. Update the handler to use `PrintWriter` instead of `DataOutputStream` with `autoFlush=true`.
3. Each lobby should have a list of the connections that have entered the room.

## Sprint board (2th edition):

Sprint 1  | Sprint 2  | Sprint 3
  ---     |   ---     |   ---
[#1 Listen for connection](https://github.com/niiicolai/med3-miniproject-server/issues/1) | [#3 Command Handler](https://github.com/niiicolai/med3-miniproject-server/issues/3) | [#4 Join lobby](https://github.com/niiicolai/med3-miniproject-server/issues/4)
[#2 Close connection](https://github.com/niiicolai/med3-miniproject-server/issues/2) | None | [#5 Find lobby](https://github.com/niiicolai/med3-miniproject-server/issues/5)
None  | None | [#6 Create lobby](https://github.com/niiicolai/med3-miniproject-server/issues/6)
None  | None | [#7 Close lobby](https://github.com/niiicolai/med3-miniproject-server/issues/7)
None  | None | [#9 Cache lobby print writers in a list](https://github.com/niiicolai/med3-miniproject-server/issues/9)
None  | None | [#12 Broadcast message with DateTime and name to the list of lobby print writers](https://github.com/niiicolai/med3-miniproject-server/issues/12)
None  | None | [#17 Exit lobby](https://github.com/niiicolai/med3-miniproject-server/issues/17)
None  | None | [#18 Close connection to server by command](https://github.com/niiicolai/med3-miniproject-server/issues/18)

#### Retrospective summary:
1. Each handler should have their own `id` and `username`.
2. The first message from the client should be saved as the connection's username.
3. The server should be able to return a help message to the client.
4. The server should be able to broadcast messages to all clients within a lobby room.
5. The client should be returned a welcome message when connected.

## Sprint board (3th edition):

Sprint 1  | Sprint 2  | Sprint 3
  ---     |   ---     |   ---
[#1 Listen for connection](https://github.com/niiicolai/med3-miniproject-server/issues/1) | [#3 Command Handler](https://github.com/niiicolai/med3-miniproject-server/issues/3) | [#4 Join lobby](https://github.com/niiicolai/med3-miniproject-server/issues/4)
[#2 Close connection](https://github.com/niiicolai/med3-miniproject-server/issues/2) | None | [#5 Find lobby](https://github.com/niiicolai/med3-miniproject-server/issues/5)
None  | None | [#6 Create lobby](https://github.com/niiicolai/med3-miniproject-server/issues/6)
None  | None | [#7 Close lobby](https://github.com/niiicolai/med3-miniproject-server/issues/7)
None  | None | [#9 Cache lobby print writers in a list](https://github.com/niiicolai/med3-miniproject-server/issues/9)
None  | None | [#12 Broadcast message with DateTime and name to the list of lobby print writers](https://github.com/niiicolai/med3-miniproject-server/issues/12)
None  | None | [#17 Exit lobby](https://github.com/niiicolai/med3-miniproject-server/issues/17)
None  | None | [#18 Close connection to server by command](https://github.com/niiicolai/med3-miniproject-server/issues/18)
None  | None | [#19 Add an unique ID to all handlers.](https://github.com/niiicolai/med3-miniproject-server/issues/19)
None  | None | [#20 Add Help, Exit server, reformat if else statement](https://github.com/niiicolai/med3-miniproject-server/issues/20)
None  | None | [#21 Add broadcast, join, find, create, leave method to lobby](https://github.com/niiicolai/med3-miniproject-server/issues/21)
None  | None | [#22 Add Handler message method, and welcome](https://github.com/niiicolai/med3-miniproject-server/issues/22)
None  | None | [#23 Add lobby classes to commandhandler](https://github.com/niiicolai/med3-miniproject-server/issues/23)
None  | None | [#25 Use @Override annotation](https://github.com/niiicolai/med3-miniproject-server/issues/25)
None  | None | [#26 Move unspecified numbers into final variables](https://github.com/niiicolai/med3-miniproject-server/issues/26)
None  | None | [#27 Move unspecified strings into static final variables](https://github.com/niiicolai/med3-miniproject-server/issues/27)
