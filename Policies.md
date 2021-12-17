## Issues Policies
- Ideas are to be made into issues, placed in the to-do list and discussed
- Rejected ideas are to be placed in archive
- Approved ideas are to be placed in progress and assigned 
- Once completed, review with team and either keep in progress or move to completed by the person assigned

## Contributing Policies
- If .gitignore does not contain the following on your local: .idea, *.xml, *.iws, *.iml, *.ipr, then please add before committing/pushing
- Never push a file you did not create or edit that you know of. If you are unsure, don't do it!
- If you do get one, talk with team and add to .gitignore as needed
- Always pull at the start of the day to avoid merge conflicts
- Always pull before a push to avoid merge conflicts
- Pull requests/branches as of now will not be used but may be potentially incorporated in the future depending on the project

# Deployment
## Deployment system

- Deployment will be run by Raspberry Pi
- All files and commands have been added to the raspberry pi terminal
- Raspberry Pi can be accessed through Virtual-Network-Computing View and will be shared by email
## Updating Code
- Once on Raspberry Pi, open the terminal
- Type in "git pull" to pull the code(make sure you have "/PARK-tech" before it)
- If something was added to requirements.txt type in "sudo pip install -r requirements.txt"
- Lastly, restart service with "sudo systemctl restart homesite.service"

### Details
- All code before the end of class on Thursdays are to be pushed collectively.
- You may work afterwards individually, but have distinct deadline:
- DEADLINE: Every Thursday at 6pm (push code)
- Once proper commits are pushed, close and move appropriate issues and scrumboard tasks.
- Update README and Timebox
- Review Ticket to be updated with what's completed as final update, then send to teacher for live review with runtime link.

### Screenshot of HTTPS nginx config file for reference: 
<img width="683" alt="httpsscreen" src="https://cdn.discordapp.com/attachments/749509501773807677/921201293039648768/Screen_Shot_2021-12-16_at_4.43.11_PM.png">

### Screenshot of Service file for reference:
<img width="668" alt="serviceconfig" src="https://cdn.discordapp.com/attachments/749509501773807677/921201340724703272/Screen_Shot_2021-12-16_at_4.43.53_PM.png">
