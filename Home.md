## Required methods
Iki

`Agent environment.getAgentByUUID(UUID id)`

## Required arguments
Iki

`Circle2f influence.circle`
`boolean agent.touchR / boolean agent.touchL / boolean agent.touchB / boolean agent.touchT`

##Required modifications
DBB

`The map of agentBody in the environment should use wave/body/AgentBody.java, not the AgentBody of the framework.
The method getAgentBodyFor(UUID) should be implemented.
