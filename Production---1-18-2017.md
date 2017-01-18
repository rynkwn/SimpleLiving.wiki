# Overall Process
As time goes on, I'm leaning more and more towards a turn-based style for the economic screens. Every turn, people and resources are allocated towards various ends, which in turn produce something.

You can imagine that every turn is spent filling up an "Intention Block", which stores information as to who does what, and ultimately what resources are allocated towards what. At the end of the turn you execute every action inside the Intention Block.

For simplicity, I'm going to call all economic activities "Factories". The above implies that every factory can basically stockpile inputs. You can imagine, for example, that a farm requires an extensive amount of manpower in order to actually produce its output.

One difficult that comes to mind however is what these inputs should be imagined as. On one hand you have pretty concrete things such as "water" or "iron ore". But on the other hand you have abstract concepts like "man-hours" or simply "time".

# Items

For the moment, it seems most sensical to treat the abstract concepts as explicitly coded/measured values. I.e., man-hours could be some integer that we keep track of.

Items also seem to have an implied quantity. That'll definitely make it much easier to keep track of, rather than spawning many, many copies of some basic object.