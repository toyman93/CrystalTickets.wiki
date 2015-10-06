# Sprint 1
###Software Increment Summary
For the first sprint, there were initial organisational tasks such as setting up the development environment including downloading the latest Unity Engine and making initial commit to the Git repository. All members were invited to the Trello board, and columns were created respectively for Backlog, Sprint (Doing) and Done. Before the first sprint planning session, a meeting was held with the customer to gather the list of user stories which were added into the backlog. For the first sprint, four basic stories were completed.

**Number of stories completed:** 4
* (UID: 0) Set up dev environment / organisational tasks
    * Weighting: 2
    * Acceptance Criteria:
        * Download and install latest version of Unity Engine
        * Make initial push to git repo
        * Complete the Trello backlog
* (UID: 1) Create a scene for the game start screen
    * Weighting: 4
    * Acceptance Criteria:
        * A game start up screen showing up to 5 game options
        * Each button should lead to the respective game level/mode
        * Replace placeholder sprites with real ones
* (UID: 17) Platforms
    * Weighting: 2
    * Acceptance Criteria:
        * Create an area in the map the player can stand on
* (UID: 21) Jump through platforms
    * Weighting: 1
    * Acceptance Criteria:
        * The player can jump onto the platform from beneath

**Acceptance tests:**
* (UID: 0) Making the first commit to the repo was sufficient for the setup.
* (UID: 1) The customer interacted with the game start screen, and tried to navigate using the placeholder buttons. Customer gave positive feedback on usability and layout.
* (UID: 17 & 21) Create a mock player and try to jump onto and stand on platforms. This was successful and demoed to the customer. There were further discussions on game mechanics.

**Actual velocity vs estimated velocity:** 6/8

**Reflection points from retrospective:**

The first sprint went well overall. Some of the members were unfamiliar with Trello, but soon found it easy to use. Some members were reluctant to make changes to the user stories on Trello such as moving a card. As a team we emphasised the importance of shared ownership, and this gave us more confidence to make changes on Trello.

# Sprint 2
###Software Increment Summary
For the second sprint, the team focused on developing mechanisms for player character movement, physics, and for controlling the player’s movement. This was integrated with animations for the player (running, shooting, and jumping) which were linked to new player states. The team and customer agreed on which sprites to use for the player character.

**Number of stories completed:** 5
* (UID : 10) Character moves vertically
    * Weighting: 1
        * Acceptance Criteria:
            * Character can move up or down on the screen
            * Character can move up/left or up/right on the screen
* (UID : 9) Character moves horizontally
    * Weighting: 1
        * Acceptance Criteria:
            * Character can move left or right on the screen
* Find and animate the player character sprite
    * Weighting: 3
    * Acceptance Criteria:
        * Spritesheets found for player character
        * Player character is animated
* (UID : 15) Gravity
    * Weighting: 1
    * Acceptance Criteria:
        * Characters and objects are affected by gravity
* Camera follows character
    * Weighting: 3
    * Acceptance criteria:
        * Camera follows player horizontally, but character is not always in the horizontal centre depending on the X coordinate
        * Camera follows player vertically, but character is not always in the vertical centre depending on the Y coordinate

**Acceptance tests:**
* (UID : 10, 9, 15) The team demoed the player movement and control to the customer. The customer was allowed to try playing the game himself in order to give feedback on the feel of the character movement. Feedback was positive, but it was highlighted that parameters like run speed and jump force could still be honed in order for the game to ‘play well’.

**Actual velocity vs. estimated velocity:** 9/11

**Reflection points from retrospective:** 

The customer changed the meeting time as a result of personal commitments. For this reason, not all of the team members were available for the meeting. During the retrospective we discussed how it would be useful for members and the customer to be more flexible when scheduling meetings, and how changes to meeting times should be planned as far in advance as possible. Team members who had done peer programming during this sprint remarked that they had found it helpful, especially those who had previously been newcomers to Unity development. 

# Sprint 3
###Software Increment Summary
The third sprint expanded the capabilities of the environment, player, and enemies. Enemies were now able to patrol the environment. When a player enters a certain range, the enemy will turn towards the player and an ‘alert’ animation will play until the player moves out of range. The player could now shoot at enemies. Doors that could be unlocked by interacting with a lever were also added, allowing greater movement around the environment and introducing the first potential puzzle element. After the addition of aggressive enemy AI, the developed set of features should be sufficient to allow the creation of a first level.

**Number of stories completed:** 4
* (UID : 18) Environments have doors
    * Weighting: 3
    * Acceptance Criteria:
        * Triggering a corresponding lever unlocks a door
        * Moving through an entrance door teleports the character to the exit door
* (UID : 38) Enemies can detect the main character
    * Weighting: 2
    * Acceptance Criteria:
        * Enemies should be able to detect the main character when it comes into range
* (UID : 37) Enemies can move horizontally
    * Weighting: 2
    * Acceptance Criteria
        * Enemies should be able to move left or right along a predetermined path
* (UID : 12) Character can attack enemies
    * Weighting: 2
    * Acceptance Criteria
        * Player character can attack an enemy using a weapon

**Acceptance tests:**
* (UID: 12, 37, & 38) Created a mock level with enemies patrolling both on platforms and on the ground. The player character was moved in and out of enemy range in order to demo the detection feature. The player was made to attack the enemies. The customer confirmed that this all worked as he had envisioned.
* (UID: 18) Using a mock level, a team member demoed the process of unlocking a door and moving through it. This elicited positive feedback, but led to a discussion about the sort of sprites that we would need to find for the door objects. Currently, placeholders are being used. The team and customer agreed to prioritise development over finding assets, although graphics were still seen as important.

**Actual velocity vs. estimated velocity:** 9/12

**Reflection points from retrospective:**

During the retrospective we discussed whether finding assets later in the process would affect the ease with which we would be able to develop some of  the features. It was noted that we would need to account for the time involved in finding and integrating these assets (e.g. with animation state machines) in our future sprint planning. During the sprint review we had presented separate mock levels for the different branches for this increment. We decided that in the future it was important to integrate each increment’s work before each review, and that we would need to make sure we set aside time to do this. Overall, however, our collaboration and  version control workflow was found to be working smoothly. Team members were reminded of previous group projects that used Unity. A better understanding of Unity’s components and the associated files has led to far less issues when merging code in this project.

# Sprint 4
###Software Increment Summary
In our fourth sprint, we focused on refining features from the previous sprints, especially the first level, since it was a mock level. The level was redesigned to match the gameplay and story. The player and enemy mechanics were improved. Also during the refining process, environmental objects had a new makeover with sprites.

**Number of stories completed:** 6
* (UID : 20) Environments have traps
    * Weighting: 3
    * Acceptance Criteria:
        * Inflict damage to the player on collision, decrease health.
* (UID : 25) Environment hide characters and objects that are on platforms above them
    * Weighting: 1
    * Acceptance Criteria:
        * Player doesn’t trigger enemy when above platform
* (UID : 24) Characters are not able to see or detect other characters or objects that are behind a closed door.
    * Weighting: 1
    * Acceptance Criteria
        * Player doesn’t trigger enemy when behind door
* (UID : 101) Refactor main character
    * Weighting: 3
    * Acceptance Criteria
        * Player movement and attack should be smoother
* (UID : 27) First level: forest/jungle
    * Weighting: 6
    * Acceptance Criteria
        * Playable first level map
* (UID : 102) Find sprite / Animate Character
    * Weighting: 3
    * Acceptance Criteria
        * Character animates in game

**Acceptance tests:**
* (UID: 20) Jump on top of a trap and validate health decrease.
* (UID: 24, 25) Position the player on the platform or behind door appropriately away from the enemy’s view and validate no change in enemy state.
* (UID: 101) Player controls should work seamlessly, when moving and shooting.
* (UID: 27) Play the first level and be able to complete it.
* (UID: 102) Check the animation works in game for the player when moving, jumping and shooting

**Actual velocity vs. estimated velocity:** 17/17

**Reflection points from retrospective:**

Our actual velocity for the first time matched the estimated velocity, which was a big achievement for us. We feel that we planned more realistically and divided the tasks well. In terms of implementation, a lot of features that were delivered this sprint involved manual creation of Unity game objects rather than scripting. 