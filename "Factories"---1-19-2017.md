# I'm calling all production mechanisms "factories"

So the structure right now is fairly simple.

I have the Factory class, which has a few explicitly defined values and a list of inputs and outputs, which are FactoryDescriptions. Each FactoryDescription is intended to characterize an item reagant. For example, water as it's needed for a farm.

There are a number of difficulties down the line though. Say you're a sheep. Do you own a factory to produce wool? Likely not. Chances are, things that are naturally defined as part of the growth of an entity will be part of the entity (and defined in the entity class.)

So what are Factories? They are static structures that can produce some item. In other words, they're basically a capital investment. They're the well, the farm, the blacksmith, e.t.c.

# How do we produce a given item? Or require a given item?

This is a problem I've wrestled with pretty consistently. What I'm thinking of in the future is a crafting system based on manipulable components. A long sword, for example, is a fairly long handle and a much longer blade. So you can imagine it being built on those two components.

Does this mean though that I should pre-define all those components in some file? What's a good way to define those components? Should Factories focus on building just components, and maybe I'll have a different system in place to construct more complicated things?

# Components

So what should define a component? Let's nail down what a component is conceptually first. Intuitively, a component should represent some basic part of a larger machine, and which allows flexibility in user creations. In the short term you can imagine the longsword example, in the longer term I'm hoping to allow for vehicles and more complicated devices.

If we define a component as a basic part of a larger machine, then you can recognize that they're really just more resources. If anything, they're just a refined resource. So a component isn't, for example, water. But why are they necessarily different?

Another thing to note is that every component should carry some sort of ability or property. A handle has a clear purpose: now you can hold this item. Perhaps you can attach a second handle to it of some heavier material, and you've approximated a club or mace. I'm wondering if this should be a differentiating aspect between components and raw materials (such as water). But you can also imagine that water has a use: i.e., cooling a larger system. Or raw stone, which could also be affixed to a handle. Or maybe decorating your clothing with a gem.

Maybe components and raw resources should actually be identical. I can see that as desirable. Especially since I'll be defining both anyways.

Big question then: How should I define raw resources/components in my data file? Clearly a couple things matter to me:

Name, Weight, Special Effect (i.e., allows holding. Allows cooling.), Special Effect Value, Special Effect 2, Special Effect 2 Value, Special Effect 3, ...

Probably in something like a DOM structure, where the Name is the least-indented property.

So perhaps one thing that makes sense: when you create a larger object (a consumable, a weapon, a piece of clothing), you choose what special effect to use from your components.

Ultimately you'll probably save these decisions as DESIGNS, which will allow you to mass-produce specific objects. These ideas sound good to me.