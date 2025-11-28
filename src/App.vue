<template>
  <main class="card" role="main">
    <h1 class="title">Отправить / Получить сообщение</h1>

    <label for="message">Сообщение для отправки</label>
    <textarea
      id="message"
      v-model.trim="message"
      placeholder="Напишите что-нибудь..."
      @keydown.ctrl.enter.prevent="sendMessage"
    ></textarea>

    <div class="row">
      <button class="btn-send" :disabled="loadingSend" @click="sendMessage">
        {{ loadingSend ? 'Отправка...' : 'Отправить' }}
      </button>
      <button class="btn-clear" type="button" @click="clearMessage">Очистить</button>
    </div>

    <label for="received" style="margin-top:16px">Полученное сообщение</label>
    <input id="received" type="text" v-model="received" readonly />

    <div class="row">
      <button class="btn-get" :disabled="loadingGet" @click="getMessage">
        {{ loadingGet ? 'Получение...' : 'Получить текст' }}
      </button>
    </div>

    <div v-if="status.text" class="status" :style="statusStyle" aria-live="polite">
      {{ status.text }}
    </div>
  </main>
</template>

<script setup>
import { ref, computed } from 'vue';

const message = ref('');
const received = ref('');
const status = ref({ text: '', isError: false });
const loadingSend = ref(false);
const loadingGet = ref(false);
const api = import.meta.env.VITE_API_URL || "/api/";
const endpointSet = api + 'set_text?message=';
const endpointGet = api + 'get_text';

const statusStyle = computed(() => ({
  borderColor: status.value.isError ? '#fecaca' : '#d1fae5',
  background: status.value.isError ? '#fff1f2' : '#f0fdf4',
}));

function showStatus(text, isError = false) {
  status.value = { text, isError };
}

async function sendMessage() {
  if (!message.value) {
    showStatus('Пожалуйста, введите сообщение перед отправкой.', true);
    return;
  }

  loadingSend.value = true;
  showStatus('Выполняется запрос...');

  try {
    const resp = await fetch(endpointSet + encodeURIComponent(message.value), { method: 'POST' });
    const text = await resp.text();
    if (!resp.ok) {
      showStatus(`Ошибка ${resp.status}: ${text || resp.statusText}`, true);
    } else {
      showStatus(`Успех ${resp.status}: ${text || 'Сообщение отправлено'}`);
    }
  } catch (err) {
    console.error(err);
    showStatus('Сетевая ошибка или CORS блокировка: ' + err.message, true);
  } finally {
    loadingSend.value = false;
  }
}

async function getMessage() {
  loadingGet.value = true;
  showStatus('Запрашиваем текст...');
  try {
    const resp = await fetch(endpointGet);
    const text = await resp.text();
    if (!resp.ok) {
      showStatus(`Ошибка ${resp.status}: ${text || resp.statusText}`, true);
    } else {
      received.value = text;
      showStatus(`Текст получен (${resp.status})`);
    }
  } catch (err) {
    console.error(err);
    showStatus('Сетевая ошибка или CORS блокировка: ' + err.message, true);
  } finally {
    loadingGet.value = false;
  }
}

function clearMessage() {
  message.value = '';
  status.value.text = '';
}
</script>

<style scoped>
body {
  font-family: system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial;
  margin: 0;
  background: #f6f7fb;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
}
.card {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 6px 20px rgba(20, 24, 40, 0.08);
  width: 100%;
  max-width: 520px;
}
.title {
  margin: 0 0 8px 0;
}
label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
}
textarea,
input[type="text"] {
  width: 100%;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #e6e9ef;
  font-size: 14px;
  resize: vertical;
}
textarea {
  min-height: 120px;
}
.row {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}
button {
  padding: 10px 16px;
  border-radius: 8px;
  border: 0;
  font-weight: 600;
  cursor: pointer;
}
.btn-send {
  background: #2563eb;
  color: white;
}
.btn-clear {
  background: #eef2ff;
  color: #1f2937;
}
.btn-get {
  background: #10b981;
  color: white;
}
.status {
  margin-top: 12px;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  font-size: 13px;
  color: #374151;
}
</style>

