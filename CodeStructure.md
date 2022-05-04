## Architecture Foundations
- Each site is created with its own jailed linux user.A jailed linux user has reduced previliges in case of possible hack
- $username in the documentation refers to the linux user and would have one site attached to it.
- If you ever want to delete a user, please use delete-site -u $username command to avoid any bugs

## Code Structure
There are two main folders in this repository
- The bin folder contains all the utilty  and helper scripts to acheive automation for creating,deleting,restoring web sites and apps of different types.   
- The installer folder contains bash script for installing different types of linux softwares.
- The tests scripts includes scripts to generate scaffolding of multiple type of sites. Make sure you have read the test file first before executing it.   
- The install.sh script is the main executable designed to be modified before running
