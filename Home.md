# starting point
I have a set of tasks related to the Canvas API, such as
- updating course configurations
- looking for discrepancies in API results
- verifying similarities in prod vs test/beta instances
- listing information about courses that match certain criteria

I have a bunch of standalone python scripts that use the CanvasAPI library. They reference a text file with the API credentials, and everything else is hard-coded into the scripts themselves (course id's, installed tool launch url's, etc). Switching between prod/dev/beta/local instances of canvas is done manually. Results of the scripts are usually printed out in the console or saved to a text file. 

My goal is to create a well-organized application that makes it easier to manage and extend the set of tasks, provides guardrails against accidentally changing prod data, and separates the Canvas instance configuration from the task logic.  
Initially the interface will be command-line only, but should be constructed to make it easy to add other interfaces later.
The tasks should include documentation that describes what they are for and how to use them.  I may want to use ipython notebooks to document parts of the setup process and reasons for certain design choices, details about the API, and other notes related to extending tasks.

For the initial setup, I am going to select a small set of scripts that are representative of the general kinds of tasks I want to accomplish, and created Canvas instance configuration for the production and test instances of Canvas that I most often use. Later I want to add more tasks and other instances, such as self-hosted Canvas in a docker container. Initial tasks are:
- update the configuration of an external tool matching a given launch URL to open in a new tab
- verify that the results of a certain API call always return data in the same format, or identify instances where this is not the case
- generate a list of courses that have external tool installs matching a given launch url's

I had done a little project setup in this repo months ago, and I'll leave the parts that aren't directly related to the cli app, such as the pyproject.toml and .gitignore files.  The rest of the config setup I'll wipe and start fresh. 