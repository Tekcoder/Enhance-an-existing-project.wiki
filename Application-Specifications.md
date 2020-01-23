## Todo

It creates a new Todo list.

## An in-depth analytical description of all functions:

# Controller Object

It controls and regulates interactions between Model and View.

# Parameters

    * model object The model instance
    * view object The view instance

Prototypes:

    * setView (Loads and initialize the view)
    * showAll (An event that's triggered on load, gets and displays all items in the todo-list)
    * showActive (Renders all active and uncompleted tasks)
    * showCompleted (Renders completed tasks)
    * addItem (Creates new todo task after passing in the event object, then it handles the DOM insertion thereby saving the new item in the local storage by adding ID)
    * editItem (Triggers the item editing mode by matching with the correct ID)
    * editItemSave (Finishes the item editing mode successfully and saves the change by using matched ID)
    * editItemCancel (Cancels the item editing mode)
removeItem (By giving it an ID it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.)
    * removeCompletedItems (Removes all completed tasks from the DOM and storage.)
    * toggleComplete (Gives ID and updates the state of completeness of task in the storage)
    * toggleAll (Changes the state of completeness of the tasks: on/off. Just pass in the event object)
    * _updateCount (Updates the pieces of the page which change depending on the remaining number of todos.
    * _filter (Re-filters the todo items, based on the active route.)
    * _updateFilterState (Simply updates the filter nav's selected states)

Model

Creates a new Model instance and hooks up the storage.

Parameters

    storage object A reference to the client side storage class

create

Creates a new todo model

Parameters

    title string? The title of the task
    callback function? The callback to fire after the model is created

read

Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against.

Parameters

    query (string | number | object)? A query to match models against
    callback function? The callback to fire after the model is found

Examples

model.read(1, func); // Will find the model with an ID of 1
model.read('1'); // Same as above
//Below will find a model with foo equalling bar and hello equalling world.
model.read({ foo: 'bar', hello: 'world' });

update

Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.

Parameters

    id number The id of the model to update
    data object The properties to update and their new value
    callback function The callback to fire when the update is complete.

remove

Removes a model from storage

Parameters

    id number The ID of the model to remove
    callback function The callback to fire when the removal is complete.

removeAll

WARNING: Will remove ALL data from storage.

Parameters

    callback function The callback to fire when the storage is wiped.

getCount

Returns a count of all todos

Parameters

    callback

Store

Creates a new client side storage object and will create an empty collection if no collection already exists.

Parameters

    name string The name of our DB we want to use
    callback function Our fake DB uses callbacks because in real life you probably would be making AJAX calls

find

Finds items based on a query given as a JS object

Parameters

    query object The query to match against (i.e. {foo: 'bar'})
    callback function The callback to fire when the query has completed running

Examples

db.find({foo: 'bar', hello: 'world'}, function (data) {
 // data will return any items that have foo: bar and
 // hello: world in their properties
});

findAll

Will retrieve all data from the collection

Parameters

    callback function The callback to fire upon retrieving data

save

Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties

Parameters

    updateData object The data to save back into the DB
    callback function The callback to fire after saving
    id number An optional param to enter an ID of an item to update

remove

Will remove an item from the Store based on its ID

Parameters

    id number The ID of the item you want to remove
    callback function The callback to fire after saving

drop

Will drop all storage and start fresh

Parameters

    callback function The callback to fire after dropping the data

Template

Sets up defaults for all the Template methods such as a default template
show

Creates an
HTML string and returns it for placement in your app.

NOTE: In real life you should be using a templating engine such as Mustache or Handlebars, however, this is a vanilla JS example.

Parameters

    data object The object containing keys you want to find in the template to replace.

Examples

view.show({
id: 1,
title: "Hello World",
completed: 0,
});

Returns string HTML String of an
element

itemCounter

Displays a counter of how many to dos are left to complete

Parameters

    activeTodos number The number of active todos.

Returns string String containing the count
clearCompletedButton

Updates the text within the "Clear completed" button

Parameters

    completedTodos [type] The number of completed todos.

Returns string String containing the count
View

View that abstracts away the browser's DOM completely. It has two simple entry points:

    bind(eventName, handler) Takes a todo application event and registers the handler
    render(command, parameterObject) Renders the given command with the options

Parameters

    template

