
Backend consists of:
1. Django core 
   1. Django database
   2. Wagtail CMS
2. Services:  
    1. ETM
        1. Static (technical en cost assumptions)
        2. Dynamic (ETM scenario parameters)
        3. KPIs on higher (national) level 
    2. HOLON 
        1. Pre- and postprocessor
        2. AnyLogic client
    3. Financial wizzard (t.b.a.) 


Definitions:
1. ETM scenario  
*A scenario in the ETM*
3. HOLON scenario  
*A description / data collection that describes the scope, parameters and configuration of the system in starting position*
4. Storyline mode  
   *Guided user journey that describes the evolution from starting point to the end goal*
5. Challenge mode  
   *Unguided user journey where the user takes action themselves to reach a certain set goal*

**Roles** and corresponding interface in the HOLON tool:
1. **User** - Frontend
2. **Content manager** - CMS
3. **Modelers** - Metadata admin section in CMS (requires domain knowledge)
4. **Developers** - Configs, scripts, modules & services (everything in repo)


UML / diagram missing:
1. Cost service from Quintel
2. Post- and preprocessing interface on HOLON service


Next time:
1. Define research and/or experiments that reduce uncertainty
2. Prioritize the interfaces, work out the highest priority and decide on  intermediate solutions for the other interfaces


### UML
![architecture_puzzle_v2-03](https://user-images.githubusercontent.com/14875123/195861539-1d2320bf-9269-4b30-89e0-3305899f9b79.png)

