<script setup>
import { computed, onMounted, ref } from 'vue'

const students = ref([])
const loading = ref(true)
const saving = ref(false)
const error = ref('')
const query = ref('')
const form = ref({ name: '', group: '' })

const filteredStudents = computed(() => {
  const value = query.value.trim().toLocaleLowerCase('ru')
  if (!value) return students.value

  return students.value.filter((student) =>
    [student.name, student.group].some((field) =>
      String(field ?? '').toLocaleLowerCase('ru').includes(value),
    ),
  )
})

async function loadStudents() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch('/students')
    if (!response.ok) throw new Error('Сервер не смог загрузить список студентов.')
    students.value = await response.json()
  } catch {
    error.value = 'Не удалось загрузить список студентов. Проверьте, запущен ли сервер.'
  } finally {
    loading.value = false
  }
}

async function saveStudent() {
  error.value = ''
  saving.value = true

  try {
    const response = await fetch('/students', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value),
    })

    if (response.status === 422) {
      error.value = 'Проверьте имя и группу: имя должно содержать от 1 до 50 символов, группа — до 20.'
      return
    }
    if (!response.ok) throw new Error('Не удалось добавить студента.')

    form.value = { name: '', group: '' }
    await loadStudents()
  } catch (cause) {
    error.value = cause.message || 'Не удалось добавить студента.'
  } finally {
    saving.value = false
  }
}

async function editStudent(student) {
  const name = window.prompt('Новое имя:', student.name)
  if (name === null) return

  const group = window.prompt('Новая группа:', student.group)
  if (group === null) return

  error.value = ''
  try {
    const response = await fetch(`/students/${student.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name, group }),
    })

    if (response.status === 422) {
      error.value = 'Проверьте имя и группу: имя должно содержать от 1 до 50 символов, группа — до 20.'
      return
    }
    if (!response.ok) throw new Error('Не удалось изменить данные студента.')
    await loadStudents()
  } catch (cause) {
    error.value = cause.message || 'Не удалось изменить данные студента.'
  }
}

async function deleteStudent(student) {
  if (!window.confirm(`Удалить ${student.name} из списка?`)) return

  error.value = ''
  try {
    const response = await fetch(`/students/${student.id}`, { method: 'DELETE' })
    if (!response.ok) throw new Error('Не удалось удалить студента.')
    await loadStudents()
  } catch (cause) {
    error.value = cause.message || 'Не удалось удалить студента.'
  }
}

onMounted(loadStudents)
</script>

<template>
  <main class="container">
    <h1>Список студентов</h1>

    <p class="total-count">
      Всего студентов: <strong>{{ students.length }}</strong>
    </p>

    <h2>Добавить студента</h2>
    <form class="add-form" @submit.prevent="saveStudent">
      <input
        v-model="form.name"
        type="text"
        maxlength="50"
        placeholder="Имя студента"
        aria-label="Имя студента"
        required
      >
      <input
        v-model="form.group"
        type="text"
        maxlength="20"
        placeholder="Группа"
        aria-label="Группа"
      >
      <button type="submit" :disabled="saving">
        {{ saving ? 'Добавление…' : 'Добавить' }}
      </button>
    </form>

    <h2>Все студенты</h2>

    <input
      id="student-search"
      v-model="query"
      class="search-input"
      type="search"
      placeholder="Поиск по имени или группе..."
      aria-label="Поиск по имени или группе"
    >

    <p v-if="error" class="error-message" role="alert">{{ error }}</p>

    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th scope="col">ID</th>
            <th scope="col">Имя</th>
            <th scope="col">Группа</th>
            <th scope="col">Действия</th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="loading">
            <td colspan="4" class="message-cell">Загрузка списка студентов…</td>
          </tr>
          <tr v-else-if="filteredStudents.length === 0">
            <td colspan="4" class="message-cell">
              {{ query ? 'По вашему запросу ничего не найдено.' : 'Список студентов пуст.' }}
            </td>
          </tr>
          <tr v-for="student in filteredStudents" :key="student.id">
            <td>{{ student.id }}</td>
            <td>{{ student.name }}</td>
            <td>{{ student.group || '—' }}</td>
            <td class="actions">
              <button class="edit-button" type="button" @click="editStudent(student)">Изменить</button>
              <button class="delete-button" type="button" @click="deleteStudent(student)">Удалить</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </main>
</template>
