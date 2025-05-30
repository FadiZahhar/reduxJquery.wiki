### Objective:

* Load tasks initially from a remote REST API.
* Demonstrate async Redux actions clearly using Redux Thunk.
* Manage loading state and potential errors.

---

## 📌 Step 1: Adjust Store and Initial State

Update your `app.js` initial Redux setup to handle loading and error states:

```javascript
const initialState = {
    tasks: [],
    loading: false,
    error: null
};

// Updated reducer to handle loading and errors
function taskReducer(state = initialState, action) {
    switch (action.type) {
        case 'FETCH_TASKS_REQUEST':
            return { ...state, loading: true, error: null };
        case 'FETCH_TASKS_SUCCESS':
            return { tasks: action.payload, loading: false, error: null };
        case 'FETCH_TASKS_FAILURE':
            return { ...state, loading: false, error: action.payload };
        case 'ADD_TASK':
            return { ...state, tasks: [...state.tasks, action.payload] };
        case 'DELETE_TASK':
            return { ...state, tasks: state.tasks.filter((_, i) => i !== action.payload) };
        default:
            return state;
    }
}
```

---

## 📌 Step 2: Create Async Actions with Redux Thunk

Update `app.js` to define asynchronous actions:

```javascript
function fetchTasks() {
    return function (dispatch) {
        dispatch({ type: 'FETCH_TASKS_REQUEST' });

        $.ajax({
            url: 'https://jsonplaceholder.typicode.com/todos?_limit=5',
            method: 'GET',
            success: function (data) {
                const taskTitles = data.map(task => task.title);
                dispatch({ type: 'FETCH_TASKS_SUCCESS', payload: taskTitles });
            },
            error: function (jqXHR, textStatus, errorThrown) {
                dispatch({ type: 'FETCH_TASKS_FAILURE', payload: errorThrown });
            }
        });
    };
}
```

### Explanation:

* Uses `$.ajax` for jQuery-style REST calls.
* Limits fetched tasks to 5 for clarity.

---

## 📌 Step 3: Update UI for Loading and Errors

Adjust your DOM rendering logic in `app.js` to handle loading and error UI states clearly:

```javascript
function renderTasks() {
    const { tasks, loading, error } = store.getState();
    const $taskList = $('#taskList');
    $taskList.empty();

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

## 📌 Step 4: Initialize Redux Store with Middleware and Persistence

Full integration example for clarity:

```javascript
// Load state from localStorage
function loadState() {
    try {
        const serializedState = localStorage.getItem('tasksState');
        return serializedState ? JSON.parse(serializedState) : initialState;
    } catch (err) {
        console.error('Error loading state:', err);
        return initialState;
    }
}

// Save state to localStorage
function saveState(state) {
    try {
        const serializedState = JSON.stringify(state);
        localStorage.setItem('tasksState', serializedState);
    } catch (err) {
        console.error('Error saving state:', err);
    }
}

const persistedState = loadState();

const store = Redux.createStore(
    taskReducer,
    persistedState,
    Redux.applyMiddleware(ReduxThunk.default)
);

store.subscribe(() => {
    saveState(store.getState());
});
```

---

## 📌 Step 5: Complete jQuery Integration (Finalized)

Finalize your DOM interactions (`app.js`):

```javascript
$(document).ready(function () {
    store.subscribe(renderTasks);

    $('#addTaskBtn').on('click', function () {
        const task = $('#taskInput').val().trim();
        if (task) {
            store.dispatch({ type: 'ADD_TASK', payload: task });
            $('#taskInput').val('');
        }
    });

    $('#taskList').on('click', '.delete-btn', function () {
        const index = $(this).data('index');
        store.dispatch({ type: 'DELETE_TASK', payload: index });
    });

    // Fetch initial tasks from JSONPlaceholder API
    store.dispatch(fetchTasks());

    // Initial render
    renderTasks();
});
```

---

## 📌 Step 6: CSS Enhancements (`style.css`):

Optionally, add styles for error/loading:

```css
.error {
    color: red;
    font-weight: bold;
}

li {
    margin: 5px 0;
}
```

---

## 📌 **Finalized Project File Structure:**

```
redux-jquery-tutorial/
├── index.html
├── scripts/
│   ├── jquery.min.js
│   ├── redux.min.js
│   ├── redux-thunk.min.js
│   └── app.js
├── styles/
│   └── style.css
```

---

## 📌 **Final Result (Summary):**

* Redux manages application state.
* Redux Thunk handles async calls to a real REST API.
* UI reflects loading states, successful loads, and error handling.
* State persists via localStorage.
* jQuery handles DOM interactions seamlessly alongside Redux.
