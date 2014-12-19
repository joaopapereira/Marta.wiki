# General information
The Agent works like an extension of the Master, executing the work in a specific host that is required by the Master.
# Expectations
The Agent will work as a slave to the Master. The connection is bidirectional and asynchronous.
When one action is received the main Agent process will schedule the action to be executed, by one of the executors. When the time is right and there is an executor free it will pick up the action and execute it sharing the results with the Agent's main process.
# Use Cases
## Scenario 1: Agent stop
### Scenario 1.1: Master as no instructions to the agent
_Given_ The Agent is stopped

_When_ It starts

_Then_ Read the plugins present

_And_  Inform Master that it is up and as the plugins
## Scenario 2: Agent running
### Scenario 2.1: Master as immediate execution
_Given_ The Agent is running

_When_ Receives action from Master

_Then_ Schedule action to be executed immediately
### Scenario 2.2: Master as ask execution in future
_Given_ The Agent is running

_When_ Receives action from Master
### Scenario 2.3: Executed ended work
_Given_ The Agent is running

_When_ Executer inform that ended the work

_Then_ Pick the information from the Executor

_And_  Send the information to the Master
### Scenario 2.4: Nothing to report
_Given_ The Agent is running

_When_ Time out ocur without any executions

_Then_ Inform Master that is still Alive
### Scenario 2.5: Master stop Agent
_Given_ The Agent is running

_When_ Receive action from Master

_Then_ Stop all executor

_And_  Stop itself
## Scenario 3: Agent executor running
### Scenario 3.1: Nothing need to be done
_Given_ The Executor is sleeping

_When_ The Executor wake up

_Then_ Check the schedule for work

_And_  Go back to sleep
### Scenario 3.2: Task need to be executed
_Given_ The Executor is sleeping

_When_ The Executor wake up

_Then_ Check the schedule for work

_And_  Run the task using the correct plugin

_And_  Store result in shared memory

_And_  Go back to sleep