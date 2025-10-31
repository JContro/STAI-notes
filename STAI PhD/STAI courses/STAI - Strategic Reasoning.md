

MAS (multi agent systems) are a convenient way to model different environments. 

agents can be:
- reactive
- pro-active
- autonomous
- goal directed 
- social
- embodied
- rational - do the right thing (ie profit maximisers)

Common features:
1. an agent acts
2. act: sequence of observations -> action

Claim:
in most areas of AI it is worth reasoning with MAI

### Concurrent Game Structures
extension of transition systems to represent multi-agent systems. 
a concurrent game structure is a tuple M = <Agt, St, Act, d, o, V>
- Agt: finite set of agents
- St: a set of states
- act: a finite set of actions
- protocol d: agt x St defines actions available to an agent in a state
- o: St x Act is a (partial) transition function that assigns outcome state
- V: is a valuation of atoms

Claim:
Logic and MAS are a good match 

the approach is called model checking
`Given a system S and specification P, does S satisfy P`

automated verification Verics - MCMAS 

Model checking is an automated technique that , given a finite-state model of a system and a formal property, systematically checks whether this property holds for that model



What agents can achieve
- alternating-time temporal logic ATL  - this language used to represent logic

$$<<A>>\gamma$$
means coalition A have a strategy to obtain gamma

There are two types of formulas: 
- state formulas
- path formulas 


A strategy is a conditional plan