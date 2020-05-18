Heuristics have been added to represent general tendencies that good formant tracks tend to follow. The heuristics greatly increase the accuracy of the tracker. These can be turned on/off in the settings, and the frequency at which the heuristic kicks in. Heuristics are implemented in a very primitive manner: if a rule is broken, a penalty of 10000 is added to the error for the track. This takes the analysis out of contention unless all analyses are penalized, and makes it easy to see which analyses were penalized for violating a heuristic.

The heuristics are:

* maximum F1 frequency: median F1 frequency should not be higher than 1200 Hz.

* maximum F2 bandwidth: median F2 bandwidth should not be higher than 500 Hz.

* maximum F3 bandwidth: median F3 bandwidth should not be higher than 600 Hz.

* maximum F4 bandwidth: median F4 bandwidth should not be higher than 900 Hz.

* minimum F3-F2 difference: unless F1 < 450 Hz, F2 and F3 should be at least 500 Hz apart. 