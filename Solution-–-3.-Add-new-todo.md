## Instructions

Implement a feature to add a new todo.

## Hints

- Create an `async` callback function `onAdd`
- Create a `NewTodoForm` component
- Pass `onAdd` as a prop to `NewTodoForm` to be executed `onSubmit` of a `form` element

## Code snippets

Todo.js
```javascript
import NewTodoForm from './NewTodoForm';

// ...

  async function onAdd(val) {
    try {
      const todo = {
        title: val,
        completed: false
      };
      const response = await TodoService.post(todo);
      setTodos([...todos, response.data]);
    } catch (error) {
      toastr.error(error);
    }
  }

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