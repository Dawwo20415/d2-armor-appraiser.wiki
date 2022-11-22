# Stat Divergence
_Version 1.0_ | _By [Dawwo](https://github.com/Dawwo20415)_

This is a simple algorithm that evaluates individual armor items in isolation. And scores them based on 3 factors:
* Weight of preferred stats;
* Divergence of individual stats;
* Closeness to a multiple of 5 for the total sum of all item stats;

Please keep in mind that this algorithm does not take into account knowledge the community now has on how destiny actually rolls armor stats, I used this algorithm personally before I started working on this website and way before I knew how it actually worked, I'm working on a new algorithm that takes all of that into account but I wanted to get the site out before, because I feel like this algorithm is **good enough** for most destiny 2 causal players that are having vault problems.

This algorithm assumes that every evaluated item is either masterworked or not, it does work on mixed lists but comparison between masterworked and not masterworked items becomes meaningless, on account of the difference in the value of stats. This is **not** a be all end all to determine if a scored item is worth keeping or not, like the site itself this is meant to be a tool to help players make decisions on their own.

## Algorithm Steps
### Stat Weights
The algorithm takes as input the item to be evaluated and an **array of 6 integers** that can take values from 1 to 7, those represents destiny 2's armor 6 main stats (`Example | Weights:[5,4,4,1,6,2]`) **in this order**: 
*_Mobility_ (mob)
*_Resilience_ (res)
*_Recovery_ (rec)
*_Discipline_ (dis)
*_Intellect_ (int)
*_Strength_ (str)

These weights determine how important and valuable a certain stat is compared to other, the higher the weight the higher value a certain stat will have in the end result. As in a stat with a weight of 6 in `mobility` will grant better score to armor items with high mobility. If the weights have all the same value then it is the same as not considering any stat as _preferred_ and 2 items with the same distribution but in different stats will result in the same score.

The absolute values of the weights matter very little as what the algorithm uses is the proportion between the weights, because of that the values have been constrained between 1 and 7, to make sure that most possible **meaningful** possibilities could be expressed, without cluttering the user interface with meaningless values. with any weights more distanced that 1 value per stat, the final score and item scoreboard position doesn't change significantly. 

This weight array is used to calculate the first **partial score** which I called `weighted_total`, it multiplies every stat of the armor item by the proportional weight of the corresponding stat, where `weight_sum` is the sum of all weights absolute values to make the proportion, here is the pseudo-code of the process:

```
weighted_total = 0;
for (i = 0; i < 6; i++) {
  weighted_total += (armor_item_stats[i] * (1 + (weight[i] / weight_sum)); 
}
```
A higher `weighted_total` means that the item has higher value in the desired stats, and thus is more valuable to the player. 

The obvious shortcoming of this system is that a player may value different stats in different builds, and this is something that I might work on in a future version of this algorithm but in the current sandbox where Warlocks and Titans almost exclusively value Recovery and Resilience in a all or none fashion, Hunters always value either Mobility above all else or all 3 primary stats, intellect is rarely worth above a 50 total; the biggest variance is in Discipline and Strength. Stat distribution is pretty homogeneous across builds, except for some edge-cases, therefore I'm putting this particular shortcoming low in the priority list of things to change. The intended use for is site is to clean up after the build creation process anyway, so this shouldn't be a problem faced by most users. 

### Stat Total

This is the second **partial score** and measures how distant an item stat total (the sum of all stats values) is close to a multiple of 5. This is meant to mitigate wasted stats in future build-crafting. This has been chosen because the algorithm does not take into account combination of items that might result in no wasted stats, but evaluates items individually and takes the safest approach. The pseudo-code for this calculation is the following:

```
armor_tier = Math.round(armor_stats_tot / 5);
dist_from_m5 = Math.abs((armor_tier)*5 - armor_stats_tot);
armor_value = armor_tier - dist_from_m5 - 9;
```

This calculation results in the following graph for the evaluation function: ![](https://github.com/Dawwo20415/d2-armor-appraiser/blob/development/documentation_images/distance%20from%20multiple%20of%205.PNG)

Where on the _y axis_ is `armor_value` and on the _x axis_ is `armor_stats_tot`. The value 9 adjusts the curve to cross the 0 threshold around a total stat value of 55, as anything below it is basically worthless in terms of destiny armor. In future iterations of this algorithm I might make this value customizable by the user. 

### Stat Divergence

This section is the meat of the algorithm, the whole idea is based around the notion that **a stat distribution is better the more heterogeneous it is** as in the best theoretical stat distribution for a masterworked piece of armor is something like [4,4,31,4,31,4] with 2 big spikes and all other stats at minimum, no stats wasted. So the algorithms cumulatively calculates the absolute value of the difference between each stat value and then maps the final result. Follows the pseudo-code for the calculation: 

```
stat_comulative_score = 0;
for (i = 0; i < 6; i++) {
  for (j = 0; j < 6; j++) {
    if (i == j) {continue;}
                
    stat_comulative_score += Math.abs(armor_item_stats[i] - armor_item_stats[j]);
  }
}

stat_comulative_score /= 464;
```

The mapping is done from the range (0,464) to the range (0,1) as 464 is the theoretical best score for a perfectly rolled piece of armor, and I didn't want the final score to get too inflated. 

### Combining the partials

The 3 partial scores are simply multiplied with one another, in the future I might make it a bit more complex (the main idea is giving different weight to different partials) but for now it works and is a pretty good indicator of how much is worth keeping a specific item in your inventory/vault.

## Tests for this algorithms
Every iteration of the algorithm goes trough these tests to preserve integrity, if you find a peculiar situation in which the algorithm doesn't hold up the set goals, contact [me](https://github.com/Dawwo20415) and I will try to fix the problem.