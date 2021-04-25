### Summary of accomplishments, tasks worked on, tasks completed
This week was focused on testing my loadbalancer.py program. After my initial test, I discovered that the loadbalancer was not correctly identifying connections between the hosts and switches. I then modified the script to account for this and ran into some unforeseen errors. While the loadbalancer can know to distinguish established port connections, it is having difficulty adding flow connections between them.

### Issues encountered and how you addressed them
My first issue with not correctly identifying point connections was fixed by breaking down REST data into a JSON format that could easily be read and stored. This then led to a new issue which I am currently working on with establishing flow connections between hosts.

### Skills acquired or strengthened and lessons learned
Troubleshooting network connections between switches and hosts.

### Thoughts/ideas that may impact the next week of work on your Capstone
While I do have enough to give a presentation, I hope to fix these last few errors to show off the potential of the loadbalancer.