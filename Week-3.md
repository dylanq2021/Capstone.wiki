### Summary of accomplishments, tasks worked on, tasks completed
This week my accomplishments for my project were to finalize the errors I made in my POX script. There was an error with packet handling when a new host was added to the network and the packets would remain stuck in the switch and would not go to any destination. By adding in error handling and setting up a default return to the sender if there are no destinations available fixed this error. Besides the clean-up, I recorded my sprint 1 demonstration.

### Issues encountered and how you addressed them ###
PAckets that were sent that could not find a valid destination would stay trapped in the switch until their TTL died. Adding in a return to sender message and action resolved this issue.

### Skills acquired or strengthened and lessons learned ###
Error handling and troubleshooting where the packet was getting trapped and why it was getting trapped there. I was observing that some packets were entering the switch and were not leaving. This narrowed down what was happening to them.

### Thoughts/ideas that may impact the next week of work on your Capstone ###
I should be all set to move onto setting up my operating system on the switch.

