**Objective:**

* Ensure task input is validated before adding to Redux store.
* Clearly display validation errors to the user.

---

## 🚩 **Step 1: Update Redux State to Handle Validation Errors**

Enhance your initial Redux state in `app.js`:

```javascript
const initialState = {
    tasks: [],
    loading: false,
    error: null,
    validationError: null // Add this
};
```

### Update your Reducer:

```javascript
function taskReducer(state = initialState, action) {
    switch (action.type) {
        case 'FETCH_TASKS_REQUEST':
            return { ...state, loading: true, error: null };
        case 'FETCH_TASKS_SUCCESS':
            return { ...state, tasks: action.payload, loading: false, error: null };
        case 'FETCH_TASKS_FAILURE':
            return { ...state, loading: false, error: action.payload };
        case 'ADD_TASK':
            return { ...state, tasks: [...state.tasks, action.payload], validationError: null };
        case 'DELETE_TASK':
            return { ...state, tasks: state.tasks.filter((_, i) => i !== action.payload) };
        case 'SET_VALIDATION_ERROR':
            return { ...state, validationError: action.payload };
        case 'CLEAR_VALIDATION_ERROR':
            return { ...state, validationError: null };
        default:
            return state;
    }
}
```

---

## 🚩 **Step 2: Add Validation Action Creator**

```javascript
function validateTaskInput(task) {
    return function (dispatch) {
        if (!task || task.trim().length === 0) {
            dispatch({ type: 'SET_VALIDATION_ERROR', payload: 'Task cannot be empty.' });
            return false;
        }
        if (task.trim().length < 3) {
            dispatch({ type: 'SET_VALIDATION_ERROR', payload: 'Task must be at least 3 characters long.' });
            return false;
        }
        dispatch({ type: 'CLEAR_VALIDATION_ERROR' });
        return true;
    };
}
```

---

## 🚩 **Step 3: Update jQuery Interaction with Validation Logic**

Update your event listener (`app.js`):

```javascript
$('#addTaskBtn').on('click', function () {
    const task = $('#taskInput').val().trim();
    const isValid = store.dispatch(validateTaskInput(task));

    if (isValid) {
        store.dispatch({ type: 'ADD_TASK', payload: task });
        $('#taskInput').val('');
    }
});
```

---

## 🚩 **Step 4: Update UI to Show Validation Errors**

Adjust the DOM rendering logic (`app.js`):

```javascript
function renderTasks() {
    const { tasks, loading, error, validationError } = store.getState();
    const $taskList = $('#taskList');
    const $errorContainer = $('#errorContainer');

    $taskList.empty();
    $errorContainer.text('');

    if (validationError) {
        $errorContainer.text(validationError);
    }

    if (loading) {
        $taskList.html('<li>Loading tasks...</li>');
        return;
    }

    if (error) {
        $taskList.html(`<li class="error">Error loading tasks: ${error}</li>`);
        return;
    }

    tasks.forEach((task, index) => {
        $taskList.append(`
            <li>
                ${task} <button class="delete-btn" data-index="${index}">Delete</button>
            </li>
        `);
    });
}
```

---

## 🚩 **Step 5: Update HTML for Error Display**

Adjust your `index.html` to have an error container:

```html
<div id="app">
    <h1>Task Manager</h1>
    <input type="text" id="taskInput" placeholder="Add a new task...">
    <button id="addTaskBtn">Add Task</button>
    <div id="errorContainer" class="validation-error"></div>
    <ul id="taskList"></ul>
</div>
```

---

## 🚩 **Step 6: CSS Enhancements (`style.css`)**

Style your error messages clearly:

```css
.validation-error {
    color: red;
    margin-top: 10px;
    font-weight: bold;
}
```

---

## ✅ **Final Implementation: Full Workflow**

* User inputs a task and clicks "Add Task".
* Redux validates task input via `validateTaskInput`.
* If invalid, validation error is displayed below input.
* If valid, task is added, and input clears.
* Errors persist until fixed by the user.

---

## 📌 **Example Validation Rules Used:**

* Task cannot be empty.
* Task must be at least 3 characters.

You can expand with more validation as needed (special characters, length limits, etc.).

---

## 🚩 **Final Enhanced Redux Structure Recap:**

**State management (store)**:

* `tasks`: Array of task strings.
* `loading`: Boolean indicating API loading state.
* `error`: Stores API-related errors.
* **NEW**: `validationError`: Stores form-validation errors.

**Reducer actions**:

* `FETCH_TASKS_REQUEST`: Initiates async fetch.
* `FETCH_TASKS_SUCCESS`: Successful fetch.
* `FETCH_TASKS_FAILURE`: Failed fetch.
* `ADD_TASK`: Adds a task after validation.
* `DELETE_TASK`: Removes task.
* **NEW**: `SET_VALIDATION_ERROR`: Sets validation error message.
* **NEW**: `CLEAR_VALIDATION_ERROR`: Clears validation errors.

---

## ✅ **Robustness Achieved:**

* Proper separation between form validation logic and Redux state management.
* Real-time validation feedback.
* UI-friendly error handling integrated with Redux & jQuery.
