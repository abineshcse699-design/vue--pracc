<template>
  <div class="app">
    <h1>Todo App</h1>

    <!-- Add Task -->
    <div class="input-row">
      <input
        v-model="newTask"
        @keyup.enter="addTask"
        placeholder="Add task..."
      />
      <button @click="addTask">Add</button>
    </div>

    <!-- Search -->
    <input
      v-model="search"
      placeholder="Search tasks..."
      class="search"
    />

    <!-- Filters -->
    <div class="filters">
      <button
        v-for="f in filters"
        :key="f"
        @click="activeFilter = f"
        :class="{ active: activeFilter === f }"
      >
        {{ f }}
      </button>
    </div>

    <!-- Task List -->
    <ul class="task-list">
      <li
        v-for="task in filteredTasks"
        :key="task.id"
        :class="{ done: task.completed, editing: editingId === task.id }"
      >
        <!-- Edit Mode -->
        <template v-if="editingId === task.id">
          <input
            v-model="editBuffer"
            class="edit-input"
            @keyup.enter="finishEdit(task)"
            @keydown.esc="cancelEdit"
            @blur="finishEdit(task)"
          />
        </template>

        <!-- Normal Mode -->
        <template v-else>
          <button class="delete" @click="removeTask(task.id)">✕</button>

          <button
            class="fav"
            :class="{ active: task.favorite }"
            @click="toggleFav(task)"
          >
            {{ task.favorite ? "★" : "☆" }}
          </button>

          <input type="checkbox" v-model="task.completed" />

          <span @click="startEdit(task)">
            {{ task.text }}
          </span>
        </template>
      </li>
    </ul>
  </div>
  <vyeCounter/>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue";
import vyeCounter from "./components/vye counter.vue";


const newTask = ref("");
const search = ref("");
const activeFilter = ref("All");
const filters = ["All", "Completed", "Incomplete", "Favorite"];
const tasks = ref([]);

const editingId = ref(null);
const editBuffer = ref("");



onMounted(() => {
  const saved = localStorage.getItem("tasks");
  if (saved) tasks.value = JSON.parse(saved);
});

watch(tasks, save, { deep: true });

function save() {
  localStorage.setItem("tasks", JSON.stringify(tasks.value));
}




function addTask() {
  const text = newTask.value.trim();
  if (!text) return;

  tasks.value.push({
    id: Date.now(),
    text,
    completed: false,
    favorite: false
  });

  newTask.value = "";
}

function removeTask(id) {
  if (editingId.value === id) cancelEdit();
  tasks.value = tasks.value.filter(t => t.id !== id);
}

function toggleFav(task) {
  task.favorite = !task.favorite;
}

function startEdit(task) {
  editingId.value = task.id;
  editBuffer.value = task.text;
}

function finishEdit(task) {
  if (editingId.value !== task.id) return;

  const trimmed = editBuffer.value.trim();
  if (!trimmed) removeTask(task.id);
  else task.text = trimmed;

  cancelEdit();
}

function cancelEdit() {
  editingId.value = null;
  editBuffer.value = "";
}


const filteredTasks = computed(() => {
  return tasks.value
    .filter(t =>
      t.text.toLowerCase().includes(search.value.toLowerCase())
    )
    .filter(t => {
      if (activeFilter.value === "Completed") return t.completed;
      if (activeFilter.value === "Incomplete") return !t.completed;
      if (activeFilter.value === "Favorite") return t.favorite;
      return true;
    });
});
</script>

<style scoped>
.app {
  max-width: 750px;
  margin: 3rem auto;
  font-family: sans-serif;
}

h1 {
  font-size: 42px;
  margin-bottom: 1.5rem;
}


input {
  padding: 14px 16px;
  font-size: 18px;
  border-radius: 8px;
  border: 1px solid #ccc;
}


button {
  padding: 14px 20px;
  font-size: 18px;
  border-radius: 8px;
  cursor: pointer;
  border: 1px solid #ccc;
}

.input-row {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.search {
  width: 100%;
  margin-bottom: 1.5rem;
}


.filters {
  display: flex;
  gap: 0.8rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.filters button.active {
  background: #333;
  color: #fff;
}


.task-list {
  list-style: none;
  padding: 0;
}

.task-list li {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 0;
  border-bottom: 1px solid #eee;
  font-size: 20px;
}


.task-list li.done span {
  text-decoration: line-through;
  opacity: 0.6;
}

.delete {
  background: #e53e3e;
  color: white;
  border: none;
}


.fav {
  background: none;
  border: none;
  font-size: 24px;
  color: #999;
  cursor: pointer;
  transition: 0.2s;
}

.fav.active {
  color: red;
  transform: scale(1.2);
}

.edit-input {
  flex-grow: 1;
  font-size: 18px;
}
</style>
