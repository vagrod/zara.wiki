More on diseases [here](https://github.com/vagrod/zara/wiki/Diseases).

Every disease has a number of predefined stages that are linked in a timely fashion in a chain.\
Every stage has its own influence on player's health parameters (vitals), and side effects like inability to run or to eat, fatigue drain and alike.\
Every stage can have some treatment procedures. Those can be [treatments with consumables](https://github.com/vagrod/zara/wiki/Consumables-(pills)-Treatment) (pills and food) and [treatments with appliances](https://github.com/vagrod/zara/wiki/Appliances-(injections)-Treatment) (injections).\
When treatment is started (player took first pill or made first injection that is suitable for treatment), disease stages chain is being inverted. Now disease goes from the current stage to the healthy ("no-disease") stage. You can imagine it as an arrow that is being flipped.

If player misses his treatment (for example, he had to take pill X in two hours, but he did not), disease chain "arrow" if being inverted back, and stages again are starting to progress forward. If the treatment was failed, player must start it all over again (remember that from stage to stage, treatment most likely will differ).

Let's assume that we started to treat third disease stage. This stage describes treatment with pill `X` three times every two hours.\
We did everything correctly, and the treatment is successful. What will happen? As soon as third stage ends, second stage will be activated, and we now must follow treatment procedures for the second stage, or else treatment will be rendered failed. Second stage is expecting us to take `Y` pill twice every four hours. If we do that, disease will switch to its first stage, with its own treatment procedures that we must follow. If we fail, say, first stage treatment, we must start treating again only the first stage, the stage that we failed to treat; disease will not "roll back" to the third one.

Remember that disease can be as complex as you want. If you want "one pill to instantly cure" behavior, you can do that too. But -- on the other hand -- it can be equally as complicated as you want.