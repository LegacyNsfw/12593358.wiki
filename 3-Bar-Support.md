My C5 is almost certainly going to remain naturally aspirated, so I don't personally need a 3-bar operating system, but I don't think it would be hard to create one...

I'm not promising that I'll implement this, but if there's sufficient interest I might. However, if someone else wants to do this, I'll certainly be happy to help along the way. (That's probably the most likely outcome. I have too many irons in the fire already.) 

### Stage 1: MAP sensor scaling

Find the code that reads the MAP sensor voltage and scales it to the PCM's internal units. Change that scaling. Then look for places where that scaled value gets used, and make sure they can handle the new values.

The internal value seems to be in 1/51ths of a kpa, ranging from about 0-5000. So making it range from 0-15000 doesn't sound too problematic. 

There's a lot of code that reads this memory location though, and there are a couple of copies of this value, so all of that would need to be scrutinized. 

### Stage 2: MAP-Based Tables

There are a bunch of tables that have a MAP axis, and they would need to be rescaled. Not just the contents but also the code that does the lookups. 

The main VE table, for example.

### Stage 3: Load-Based Tables

Before looking up the value in the timing table (or any other table that uses the same load axis) the OS does some math to rescale the raw load value into something that can be used for the table lookup. So we would need to change that so the same input would range from 0.8-to-3.6 rather than the current 0.8-to-1.2. After that, the contents of all tables that use the modified load axis would of course need to be rescaled. There are a bunch...

All of these table names came from the XDF that cmaje (from pcmhacking.net) created for 12593358, and all non-alphabetic characters in the table names got converted to underscores:

SurfaceTable_25x29_Spark_Advance_Vs__Load_Vs__RPM_ _Open_Throt__Low_Oct
SurfaceTable_25x29_Spark_Advance_Vs__Load_Vs__RPM_ _Open_Throt__High_Oct
SurfaceTable_37x29_Cool_Comp_Spark_Advance_Vs__Loa d_Vs__Coolant_Temp
SurfaceTable_21x29_IAT_Spark_Advance_Correction_Vs __IAT_Vs__Load
SurfaceTable_17x29_Cat_Lightoff_Spark_Correction_V s__Engine_Run_Time_Vs__Load
SurfaceTable_25x29_Spark_Advance_Vs__Load_Vs__RPM_ _Open_Throt__High_Oct
SurfaceTable_25x29_Spark_Advance_Vs__Load_Vs__RPM_ _Open_Throt__Low_Oct

And probably also these:
SurfaceTable_13x29_Base_Spark_Adv__Vs__Load_Vs__RP M__Closed_Throt__In_P_N
SurfaceTable_13x29_Base_Spark_Adv__Vs__Load_Vs__RP M__Closed_Throt__In_Drive
SurfaceTable_13x29_EGR_Spark_Advance_Correction_Vs __Load_Vs__RPM
And another 13x29 RPM-and-Load table that I'm not sure what it's for, but all the cells are zero anyway.

### Stage 4: The long tail of other things...

I found this in the HPT forum:

"If you are over 2.32 g/cyl you will get a 1514 no matter what you do to the 1514 table. "

So that would need to be fixed as well, and it's probably a hint that there are other details that will get in the way.

I still think this is do-able though.

