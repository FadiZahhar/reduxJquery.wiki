<p>Split <code inline="">app.js</code> into clear responsibilities:</p>
<pre><code>scripts/
├── store.js         // Redux: state, reducer, store
├── actions.js       // Redux: action creators
├── api.js           // External API logic
├── dom.js           // DOM rendering &amp; events
├── main.js          // App entry point
</code></pre>
<hr>
<h2>📄 <code inline="">store.js</code> – Redux Store &amp; Reducer</h2>
<pre><code class="language-js">// Initial state
const initialState = {
  tasks: [],
  loading: false,
  error: null
};

// Reducer
function taskReducer(state = initialState, action) {
  switch (action.type) {
    case 'SET_LOADING': return { ...state, loading: true, error: null };
    case 'SET_TASKS': return { ...state, tasks: action.payload, loading: false };
    case 'SET_ERROR': return { ...state, error: action.payload, loading: false };
    case 'ADD_TASK': return { ...state, tasks: [...state.tasks, action.payload] };
    case 'DELETE_TASK': return { ...state, tasks: state.tasks.filter((_, i) =&gt; i !== action.payload) };
    default: return state;
  }
}

// Store
const store = Redux.createStore(taskReducer);
</code></pre>
<hr>
<h2>📄 <code inline="">actions.js</code> – Action Creators</h2>
<pre><code class="language-js">function setLoading() {
  return { type: 'SET_LOADING' };
}

function setTasks(tasks) {
  return { type: 'SET_TASKS', payload: tasks };
}

function setError(error) {
  return { type: 'SET_ERROR', payload: error };
}

function addTask(task) {
  return { type: 'ADD_TASK', payload: task };
}

function deleteTask(index) {
  return { type: 'DELETE_TASK', payload: index };
}
</code></pre>
<hr>
<h2>📄 <code inline="">api.js</code> – Data Fetching</h2>
<pre><code class="language-js">function fetchTasks() {
  store.dispatch(setLoading());

  $.ajax({
    url: 'https://jsonplaceholder.typicode.com/todos?_limit=5',
    method: 'GET',
    success: function (data) {
      const titles = data.map(task =&gt; task.title);
      store.dispatch(setTasks(titles));
    },
    error: function (_, __, errorThrown) {
      store.dispatch(setError(errorThrown));
    }
  });
}
</code></pre>
<hr>
<h2>📄 <code inline="">dom.js</code> – UI Rendering &amp; Event Handling</h2>
<pre><code class="language-js">function renderTasks() {
  const { tasks, loading, error } = store.getState();
  const $list = $('#taskList');
  $list.empty();

  if (loading) return $list.append('&lt;li&gt;Loading...&lt;/li&gt;');
  if (error) return $list.append(`&lt;li class="w3-text-red"&gt;Error: ${error}&lt;/li&gt;`);

  tasks.forEach((task, i) =&gt; {
    $list.append(`
      &lt;li&gt;
        ${task}
        &lt;button class="delete-btn w3-button w3-red w3-small w3-right" data-index="${i}"&gt;X&lt;/button&gt;
      &lt;/li&gt;
    `);
  });
}

function setupUI() {
  const $input = $('#taskInput');

  $('#addTaskBtn').on('click', () =&gt; {
    const task = $input.val().trim();
    if (task) {
      store.dispatch(addTask(task));
      $input.val('');
    }
  });

  $('#taskList').on('click', '.delete-btn', function () {
    const index = $(this).data('index');
    store.dispatch(deleteTask(index));
  });

  store.subscribe(renderTasks);
}
</code></pre>
<hr>
<h2>📄 <code inline="">main.js</code> – Entry Point</h2>
<pre><code class="language-js">$(function () {
  setupUI();
  fetchTasks();
  renderTasks(); // initial render
});
</code></pre>
<hr>
<h2>✅ Benefits of This Modular Setup</h2>

Concern | Location | Why it's good
-- | -- | --
Redux State | store.js | All state logic in one file
Actions | actions.js | Easy to update logic or types
API Logic | api.js | Can be mocked or reused easily
DOM Control | dom.js | UI code isolated from logic
App Bootstrap | main.js | Keeps startup logic clean and readable


<hr>
<h2>🧩 Combine With a Build Tool (Optional)</h2>
<p>If your project grows, use a bundler like <strong>Vite</strong>, <strong>Parcel</strong>, or <strong>Webpack</strong> to combine and load modules cleanly.</p>
<p>For now, you can simply include the scripts in this order in <code inline="">index.html</code>:</p>
<pre><code class="language-html">&lt;script src="scripts/store.js"&gt;&lt;/script&gt;
&lt;script src="scripts/actions.js"&gt;&lt;/script&gt;
&lt;script src="scripts/api.js"&gt;&lt;/script&gt;
&lt;script src="scripts/dom.js"&gt;&lt;/script&gt;
&lt;script src="scripts/main.js"&gt;&lt;/script&gt;
</code></pre>