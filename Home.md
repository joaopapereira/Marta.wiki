Welcome to the Marta wiki!

#Motivation:

Create an application that form a centralized point can send commands and retrieve information from a remote hosts.

The agents and the central service need to be scalable and allow the to add plugins that can do different things.

# Different parts

##The Agents
   - Minimum library need
   - Self driven(Central Service should only tell what should be run, when and when to report back, after that the agents should work by itself)
   - Support plugins

##The Central Service
   - Keep a registry of all present agents
   - Install and launch agents in remote machines
   - Save information in a persistent format
   - Human Interface
   - 