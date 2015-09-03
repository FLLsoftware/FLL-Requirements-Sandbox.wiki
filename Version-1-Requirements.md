(This is a Final Draft)

This page contains the FLL Software Version 1 requirements draft.  This page collects and formalizes requirements from the issue tracker.
# Platform Features
* Cross Platform Support: Goal is for Windows (7, 8.1, 10) support in the initial release, however long term goal is support multiple platforms, so that that should be considered for the initial development of software. 
* Localization: Software should be easily translatable and support RTL languages.
* Offline and Network: Software must support networked operation (Features defined below) and entirely offline support.  
* Scheduling file import:  Software must support importing of the schedule file as exported from the Excel Scheduler as provided to partners on the _FIRST_ Wiki.  Other import methods can be supported.
* Simple Installation: Software must be easy to install for non-technical users.
* Simple Security: Software must secure the staff side of the software with basic credential authentication to prevent unauthorized access. 
* Support for Hardware Failures: Software must support recovery in the event of software and hardware failures.
* Support for Varying Event Sizes: Software must support varying event sizes.  Software can set a maximum if performance is an issue, however the software must support a events size up to 60 teams.  

# Robot Game
This section details requirements for the Robot Game (RG) Module.
* 2015 FLL Challenge: Support for the 2015 FLL Challenge: TRASH TREK and any Challenge Updates that are released throughout the season.
* Event Display: Software must provide a "Event Display" that shows current results and rankings for teams, the challenge logo, and the event name.  
  * This score display must also support networked operation
* Match Timer: Software must support a match timer
* Match Timer With Audio Cues:  The match timer must also support audio playback for key events
  * These key events are defined to be: Match Start, Match Stop, and X Seconds Left.  The "X Seconds Left" Should be user configurable, however default will be 30.
* Paper Score Recording: Software will provide (or allow use of a third party) paper score sheet that can be inputted by a "Scorekeeper" at an event in this software.
* Practice And Officials Matches: Software must allow for practice matches and official matches with visible distinction on the Score Display.
* Score Entry with Realtime Score Calc: Software must allow for score entry and support realtime calculation of the score as it is entered. 
  * Software must also allow editing of submitted match scores.
  * Software may support networked score entry, provided proper security is in place to prevent unauthorized access.
* Score Export: Software must allow for export of the score data for use by staff:
  * Ranked output for judges (and Judging Lite)
  * Full Match result output (results of each missions for each match by team).
 