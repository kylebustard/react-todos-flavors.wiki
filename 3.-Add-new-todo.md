## Instructions

Implement a feature to add a new todo.

## Hints

## Code snippets

Todo.js
```javascript
import NewTodoForm from './NewTodoForm';

// ...

  return (
    <section>
      <article className="todoapp">
        <header className="header">
          <h1 style={{ top: '-175px' }}>todos</h1>
          <NewTodoForm addTodo={onAdd} />
        </header>
```

NewTodoForm.js
```javascript
import React from "react";

const NewTodoForm = ({ addTodo }) => {
    let input = null;
    return (
        <form
            data-testid="new-todo-form"
            onSubmit={e => {
                e.preventDefault();
                const val = input.value.trim();
                if (val) {
                    addTodo(val);
                    input.value = '';
                }
            }}
        >
            <input
                type="text"
                autoFocus
                className = "new-todo"
                placeholder = "What needs to be done?"
                ref={node => {
                    input = node;
                }}
            />
        </form>
    );
};

export default NewTodoForm;
```