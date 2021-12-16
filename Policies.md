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

- Deployment will be run by Raspberry Pi or AWS as a backup
- All files and commands have been added to the raspberry pi terminal/AWS
- Raspberry Pi can be accessed through Virtual-Network-Computing View and will be shared by email
## Updating Code
- Once on Raspberry Pi, open the terminal
- Type in "git pull" to pull the code(make sure you have "/PARK-tech" before it
- To enable service, type "sudo systemctl start homesite.service" and do that two more times replacing start with "enable" and "status"
- **List:**
- git pull
- sudo pip install -r requirements.txt
- sudo systemctl start homesite.service
- sudo systemctl enable homesite.service
- sudo systemctl status homesite.service
- and then check runtime https://parktech.cf

### Details
- All code before the end of class on Thursdays are to be pushed collectively.
- You may work afterwards individually, but have distinct deadline:
- DEADLINE: Every Thursday at 6pm (push code)
- Once proper commits are pushed, close and move appropriate issues and scrumboard tasks.
- Update README and Timebox
- Review Ticket to be updated with what's completed as final update, then send to teacher for live review with runtime link.

### Screenshot of HTTPS nginx config file for reference: 
<img width="683" alt="httpsscreen" src="https://user-images.githubusercontent.com/45216311/146446105-46a30aee-d7d3-4a54-b026-4d2214ef089d.PNG">

### Screenshot of Service file for reference:
<img width="668" alt="serviceconfig" src="https://user-images.githubusercontent.com/45216311/146446526-136f3c39-302e-4172-88b5-e53fc91e241a.PNG">
