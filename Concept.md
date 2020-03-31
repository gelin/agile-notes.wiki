Concept
=======

http://www.computerra.ru/sgolub/412387/

http://www.computerra.ru/sgolub/412883/

http://www.computerra.ru/sgolub/413949/

https://catch.com/m/BRPyh/7H9GNHS1BRk

Entities
========

There are only two entities: folders and actions (notes).

Folders create hierarchy.

Each action can be in the multiple folders (many to many relation).


Folders
-------

* Inbox
* Next actions
* Calendar (Due actions)
* Projects
    * Project A
        * Aim
        * Steps
    * Project B
* Waiting
* Somewhen
* Reference
* Trash
* Contexts
    * Context A
    * Context B
* Priorities
    * High
    * Medium
    * Low
* Persons
    * Alice
    * Bob
* Completed

Folder name is a "tag" (one of multiple) assigned to action: "Projects/Project A/Aim", "Contexts/Context A".

_a-la Gmail_

The order of subfolders and actions is important, it should be defined by the user.

There shouldn't be limitations to create new folders and subfolders by the user.

Maybe, some "system" folders can be hidden from the main menu.

Actions/notes
-------------

Text with a header. And multiple folders-"tags".

Like notes in Catch ( _Can we use hash-tags?_ )

Shortcuts
---------

Instead of moving/coping actions from folder to folder, the user can use shortcuts (_GTD comes here_).

* On the first run: creation of initial folders: "Inbox", "Projects"...
* Moving of the action to the project: moving from "Inbox" to "Projects/New project". "Aim" and "Steps" are created in the "New project".
* Setting the context: coping to "Contexts/Context A".
* Action completing: coping to "Completed" (by the click to checkbox).
* ...

According to this digram:

https://catch.com/v2/media/dist/AIADAMBQGAYDAMBQGAYDAMBQGAYDAMBRGQ2GMY3BGE2GIMRVMNSTAMBXGMZDEYZRGUYDKMBQGAYDCM3GMQKNJUWRDD63C%3D%3D%3D/ADFJQYONIVBMLUTE2OXFQ5F4YQH4MXOOBHP6YNQ%3D?.png

_Should we allow the user to create new shortcuts? Or common editing of folders-"tags" is enough?_


Sorting and filtering
---------------------

Actions in the folder should be ordered in some "natural" order (especially for steps of project). 
But it should be possible to order (and filter!) actions by another folders-"tags".

For example:
 * Filter "Next steps" by context.
 * Filter "Context A" by "Next steps", projects etc...

"Natural" sorting order can be the same as the order of the subfolders (in "Contexts", for example).


Sharing
-------

### Sharing of single actions

Using standard "send" features of Android: via e-mail or IM.

### Sharing for users

There is a Persons folder (or Carl's phone):
 * Persons
   * Alice
     * Some Action
   * Bob

If the action or folder is created (copied) to Alice folder, Alice should receive the copy of this actions. So, on Alice's phone:
 * Persons
   * Carl
     * Some Action
     
_Maybe use the folder: "Inbox/From Carl", i.e. separate outgoing and incoming folders?_

The action or folder can be shared between multiple persons. 
For example, Carl copies the action to "Persons/Alice" and to "Persons/Bob". Alice will see the action in her "Persons/Carl". 
Bob will see the action in his "Persons/Carl". If Bob updates the action, it's synronized with Carl, and then with Alice.

If Bob copy the action to "Persons/Alice", the action will be syncronized with Alice (and Carl) directly.

_Is something like GUID required to globally identify the action?_

The person folder should be associated with the person from the phone addressbook.

The synchronization should be done in peer-to-peer fashion, without any intermediate server.

When the action or folder is updated by remote person, the notification should be displayed.

_XMMP is the preffered transport for syncronization._
_Try to use builtin Google Talk._
_How Sync Providers of Android works?_

_Maybe use not "Person", but "Share" folder name?_

### Sharing of folders

Example: 

Project - "Projects/To Buy". "Projects/To Buy/Aim" is the shopping list. 
The list should be editable by multiple users simultaneously (via network).

_Is it necessary to implement this if sharing for users will be implemented?_

