I'm pretty sure I'm going to give this a shot. I just need to get wideband O2 sensors installed in my C5 first so I can check my work properly.

Opinions might differ about this, but I think GM's "Power Enrichment" approach to fueling is kinda hacky. It adds complexity and yet it takes away flexibility - the worst of both worlds.

I'd rather have a fuel table that uses the same axes as the timing table - RPM on the horizontal axis, and grams/cylinder on the vertical.  To make that work, We'd also need a compensation table based on engine coolant temperature. 

With those two changes, the Power Enrichment stuff could be disabled completely. AFR would be determined by RPM and load alone, just like the timing table. 

I found the code that loops up the open loop target AFR (or "equivalence ratio" in GM-speak) and it is only called from a couple places. The fueling mod would add a new function that calls the existing open-loop AFR function and then adds a coolant-temperature compensation. Then just modify the JSRs to the original function so that they jump into the new function. Then either tune out power enrichment by setting the enable thresholds to unrealistic values (10k RPM, 400F coolant, whatever) or maybe replace a couple of key JSR instructions with NOP instructions.
