The idea of this diagram, made with Graphviz, is to make scenario creating easier. It is kind of map that shows how to develop bot's (artificial intelligence algorithm) skills and what should be taken in consideration when skills get more difficult. So, the diagram shows how the scenarios could work together. The bigger the level, the more skills a bot needs. For example, scenario for asking for help (seen as a red highlighted path) consists of these several skills: raising hand, making noises and waving hand.

The diagram can be read from the level 1 to the last and 8th level. The easiest skills are shown in subgraph box of level 1. The skills get harder and harder when the number of level increases. This means that skills in the last level requires skills from levels before, but the lower level skills don't require any of the higher level skills.

![](https://github.com/ttokola/robonursery/blob/master/Assets/img/scenario_diagram.png)

From the diagram it can be seen that playing football requires skills to kick, communicate with other players, control (hold) a ball and move with it, for example. Shorter example is clapping hands: When clapping hands, a bot needs to know how to raise hands, how to spread them and get back together. When repeating this chain, the final skill is hand clapping. In other words, clapping hands can not be done without raising hands, spreading hands or putting them together.

Red boxes below the title "Level X" show specific information about the environment of the scenarios. Information boxes contain examples of some objects which should be added for completing scenarios in that certain level. There are pairs of arrows with dashed style. Dashed style means that the next skill can be achieved with one or both of them.

One scenario is charging (reloading the bot's ”life” battery) and it is actually one of the most important scenarios during the bot's whole lifetime. “Realizing need of charging” is shown only once in the diagram (for clarity) but the skill is needed in every scenario.

_(.dot file can be found from [/Assets/dot/](https://github.com/ttokola/robonursery/tree/master/Assets/dot). There is also file named scenarios_black with balck arrows, and that code is more simple for further edition.)_