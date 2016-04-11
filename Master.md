# General
The Master is the central point and have a bidirectional relation with all it's agents. 

Using a REST interface it will communicate with the Agents, pushing requests. When the requests are executed by the Agents it will receive a push from them informing the results.

The Interface to change information is also REST and will allow the client to schedule and check information relevant
# Use Cases
## Agent handling
### Scenario 1: Master stop
**Scenario 1.1:** Master started

    Given The Master is stopped
    When It starts
    Then Read the plugins present
### Scenario 2: Master running
**Scenario 2.1:** New Agent arrived

    Given The Master is running    
    When New Agent connects
    Then Check if Agent information checks out    
    And  Push to the Agent scheduling information for the Host/Plugins
**Scenario 2.2:** Agent leaving

    Given The Master is running    
    When Agent sent request
    Then Check if Agent information checks out    
    And  Remove Agent from the list
**Scenario 2.3:** Agent send watchdog

    Given The Master is running
    When Agent sent request
    Then Check if Agent information checks out
    And  Update the keep alive information for the Agent
**Scenario 2.4:** Agent do not answer

    Given The Master is running
    When Time out occur for a specific agent
    Then Remove Agent from list of active Agents
**Scenario 2.5:** Agent send information after being marked as dead

    Given The Master is running
    When Agent sent request
    Then Tell Agent to register again
**Scenario 2.6:** Agent send information

    Given The Master is running
    When Agent sent request
    Then Save information provided
    And  Inform Agent that the information was saved
## User handling
### Scenario 1: User stop Master

    Given The Master is running
    When User stop master
    Then the Agents will keep running and executing tasks
### Scenario 2: User start Master