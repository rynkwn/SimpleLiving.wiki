Been busy for a while, but can't sleep tonight, so will code. Still need to work on Tiles and Inventory. I think both will be very helpful. (The former crucial).

ItemDescription might be a better class than FactoryDescription however. They'd actually both serve about the same purpose. Maybe ItemAbstract? I want two things:

1) Need to account for a bunch of items of the same kind. I.e., if I have 3 water bottles, I want to see "3 water bottles", not "water bottle - water bottle - water bottle." Would also allow me to more easily set up storage in the future.

2) I want something that describes the qualities of an item, without necessarily being of the item class. This is what FactoryDescription basically does right now.

Will need to think on both a bit more I think.