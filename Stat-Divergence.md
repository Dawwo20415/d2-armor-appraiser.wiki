# Stat Divergence
_By [Dawwo](https://github.com/Dawwo20415)_

This is a simple algorithm that evaluates individual armor items in isolation. And scores them based on 3 factors:
* Weight of preferred stats;
* Divergence of individual stats;
* Closeness to a multiple of 5 for the total sum of all item stats;

This algorithm assumes that every evaluated item is either masterworked or not, it does work on mixed lists but comparison between masterworked and not masterworked items becomes meaningless, on account of the difference in the value of stats. This is **not** a be all end all to determine if a scored item is worth keeping or not, like the site itself this is meant to be a tool to help players make decisions on their own.

## Algorithm Steps
### Stat Weights
The algorithm takes as input the item to be evaluated and an **array of 6 integers** that can take values from 1 to 7, those represents destiny 2's armor 6 main stats **in this order**: _Mobility_ (mob), _Resilience_ (res), _Recovery_ (rec), _Discipline_ (dis), _Intellect_ (int) and _Strength_ (str). `Example | Weights:[5,4,4,1,6,2]`. These weights determine how important and valuable a certain stat is compared to other, the higher the weight the higher value a certain stat will have in the end result. As in a stat with a weight of 6 in `mobility` will grant better score to armor items with high mobility. If the weights have all the same value then it is the same as not considering any stat as _preferred_ and 2 items with the same distribution but in different stats will result in the same score.  


## Tests for this algorithms
Every iteration of the algorithm goes trough these tests to preserve integrity, if you find a peculiar situation in which the algorithm doesn't hold up the set goals, contact [me](https://github.com/Dawwo20415) and I will try to fix the problem.