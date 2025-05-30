## 🛠️ Step-by-Step Tutorial to Build `Task Manager` App

---

### ✅ 1. Create Folder Structure

```
task-manager/
├── index.html
├── styles/
│   └── style.css
├── scripts/
│   └── app.js
```

---

### ✅ 2. `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Redux + jQuery Task Manager</title>
  <link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css" />
  <link rel="stylesheet" href="styles/style.css" />
</head>
<body>
  <div class="w3-container w3-light-grey w3-card w3-padding" style="max-width: 600px; margin: auto; margin-top: 40px;">
    <h2 class="w3-center">Task Manager</h2>
    <input id="taskInput" class="w3-input w3-margin-bottom" type="text" placeholder="Add a new task..." />
    <button id="addTaskBtn" class="w3-button w3-teal w3-block">Add Task</button>
    <ul id="taskList" class="w3-ul w3-card-2 w3-margin-top"></ul>
  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/redux/4.0.5/redux.min.js"></script>
  <script src="scripts/app.js"></script>
</body>
</html>
```

---

### ✅ 3. `styles/style.css`

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f4;
}

button.delete-btn {
  margin-left: 10px;
}
```

---

### ✅ 4. `scripts/app.js`

```js
// STEP 1: Define initial state
const initialState = {
  tasks: [],
  loading: false,
  error: null
};

// STEP 2: Define reducer
function taskReducer(state = initialState, action) {
  switch (action.type) {
    case 'SET_LOADING':
      return { ...state, loading: true, error: null };
    case 'SET_TASKS':
      return { ...state, tasks: action.payload, loading: false };
    case 'SET_ERROR':
      return { ...state, error: action.payload, loading: false };
    case 'ADD_TASK':
      return { ...state, tasks: [...state.tasks, action.payload] };
    case 'DELETE_TASK':
      return { ...state, tasks: state.tasks.filter((_, i) => i !== action.payload) };
    default:
      return state;
  }
}

// STEP 3: Create Redux store
const store = Redux.createStore(taskReducer);

// STEP 4: Async fetch using jQuery
function fetchTasks() {
  store.dispatch({ type: 'SET_LOADING' });

  $.ajax({
    url: 'https://jsonplaceholder.typicode.com/todos?_limit=5',
    method: 'GET',
    success: function (data) {
      const taskTitles = data.map(task => task.title);
      store.dispatch({ type: 'SET_TASKS', payload: taskTitles });
    },
    error: function (_, __, errorThrown) {
      store.dispatch({ type: 'SET_ERROR', payload: errorThrown });
    }
  });
}

// STEP 5: Dispatch actions
function addTask(task) {
  store.dispatch({ type: 'ADD_TASK', payload: task });
}

function deleteTask(index) {
  store.dispatch({ type: 'DELETE_TASK', payload: index });
}

// STEP 6: DOM interactions with jQuery
$(function () {
  const $taskList = $('#taskList');
  const $taskInput = $('#taskInput');

  function render() {
    const { tasks, loading, error } = store.getState();
    $taskList.empty();

    if (loading) return $taskList.append('<li>Loading...</li>');
    if (error) return $taskList.append(`<li class="w3-text-red">Error: ${error}</li>`);

    tasks.forEach((task, i) => {
      $taskList.append(`
        <li>
          ${task}
          <button class="delete-btn w3-button w3-red w3-small w3-right" data-index="${i}">X</button>
        </li>
      `);
    });
  }

  // Subscribe Redux store to render UI
  store.subscribe(render);

  // Add new task
  $('#addTaskBtn').click(() => {
    const task = $taskInput.val().trim();
    if (task) {
      addTask(task);
      $taskInput.val('');
    }
  });

  // Delete task
  $taskList.on('click', '.delete-btn', function () {
    const index = $(this).data('index');
    deleteTask(index);
  });

  // Fetch initial tasks from API
  fetchTasks();
  render(); // First UI render
});
```

---

## ✅ Result

You’ll have a working, modern, responsive Redux + jQuery task app that:

* ✅ Loads 5 tasks from an API on page load
* ✅ Adds new tasks dynamically
* ✅ Deletes tasks from the list
* ✅ Uses Redux (no Thunk) for all state management
* ✅ Uses jQuery for DOM
