### Summary of accomplishments, tasks worked on, tasks completed
My second week with sprint project 1 was spent refining my POX switch script. I noticed that there was some inconsistency when adding new hosts to an environment and some packets were not being broadcast to only their destination, and were instead either going to everyone or were being dropped. Adding in some lines to handle dropped packets and to ensure new hosts can fit seamlessly into the environment has been my goal this week.

### Issues encountered and how you addressed them
Some packets from new hosts were being sent to all hosts and some were dropped unexpectedly. I have addressed these issues by adding in code to handle dropped packets, as well as what new hosts should do when they transmit data to another host.

### Skills acquired or strengthened and lessons learned
Troubleshooting and knowledge of what happens when packets are transmitted from new hosts to an environment.

### Thoughts/ideas that may impact the next week of work on your Capstone
While there may still be some issues with the script I haven't encountered yet, I feel that the switch is set up well enough that I can move onto the next sprint goal.