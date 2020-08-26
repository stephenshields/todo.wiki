## Below is a list of Changes and Bug fixes:

### 1. Simple typo that was preventing new todos from being added.
_Found @ controller.js line 96_<br>

    Controller.prototype.adddItem = function (title) {
Changed to <br>

    Controller.prototype.addItem = function (title) {

### 2. Bug that may lead to a potential ID conflict between duplicate ID's.
_Found @ store.js line 84_<br>

    items.forEach(function(item) {
      if (item.id === id) {
        console.log("Element with ID: " + id + " has been removed.");
       }
     );
Changed to <br>

    var newId = Date.now();

### 3. Added new checkbox CSS for todos.
_Found @ index.css line 191_<br>

    todo-list li .toggle:after {
	    content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="-10 -18 100 135"> 
    <circle cx="50" cy="50" r="50" fill="none" stroke="#ededed" stroke-width="3"/></svg>');
    }

    .todo-list li .toggle:checked:after {
	    content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="-10 -18 100 135"> 
    <circle cx="50" cy="50" r="50" fill="none" stroke="#bddad5" stroke-width="3"/><path fill="#5dc2af" d="M72 25L42 71 27 56l-4 4 20 20 34- 
    52z"/></svg>');
    }

changed to

    .todo-list li .toggle:after {
	    content: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23ededed%22%20stroke-width%3D%223%22/%3E%3C/svg%3E');
    }

    .todo-list li .toggle:checked:after {
	    content: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23bddad5%22%20stroke-width%3D%223%22/%3E%3Cpath%20fill%3D%22%235dc2af%22%20d%3D%22M72%2025L42%2071%2027%2056l-4%204%2020%2020%2034-52z%22/%3E%3C/svg%3E');
    }

### 4. Console log that displayed todo ID when deleted - removed.
_Found @ controller.js line 165_<br>

    items.forEach(function(item) {
      if (item.id === id) {
        console.log("Element with ID: " + id + " has been removed.");
      }
    );