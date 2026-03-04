# Ansible
* Configuration management
* * Other options: Salt
* Idempotent - Checks states first before determining if final state is implemented; Can be run multiple times with different results
* Agentless, uses local accounts
* Pushing Tasks over SSH
* Inventory Files - Groups of Machines to run tasks on
* Modules - Commands
* Task - Module's argument
* Play - Series of Tasks with determined hosts/inventory file
* Playbook - Series of Plays
* Community Modules - allows for more range of operations
* Use
* * Keeping systems/services updated
* Jinja Templates
* * Allows for variables, interprets variables from ansible file and converts it to the connected host