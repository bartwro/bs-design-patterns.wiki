* Memento - stores a state of Originator(e.g. document, game, drawing). Originator can later load that state. (like save and load a game)
* Originator - the object that momento keeps a state of, it supports methods to create and restore memento
* Caretaker - responsible for managing previous states.
* Mementos should be immutable value objects with state, but not behavior.