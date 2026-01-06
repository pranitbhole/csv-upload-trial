<template>
  <div class="container">
    <h1>CSV File Upload & IP Data Processor</h1>
    <p class="subtitle">Upload CSV files to expand and process IP addresses</p>

    <form @submit.prevent="handleSubmit">
      <!-- File Upload (for UI only, not used for fetch) -->
      <div class="upload-section">
        <h3 class="section-title">Single File Upload</h3>
        <div class="file-input-wrapper">
          <input type="file" accept=".csv" @change="onFileChange" />
          <label class="file-input-label">
            <span>Click to select CSV file or drag and drop</span>
          </label>
        </div>

        <div v-if="file" class="file-info show">
          <p><strong>File:</strong> {{ file.name }}</p>
          <p><strong>Size:</strong> {{ formatFileSize(file.size) }}</p>
        </div>
      </div>

      <!-- Description -->
      <div class="form-group">
        <label>Description (Optional)</label>
        <textarea v-model="description" placeholder="Enter a description for the uploaded file(s)"></textarea>
      </div>

      <!-- Checkbox -->
      <div class="checkbox-group">
        <div class="checkbox-item">
          <input type="checkbox" v-model="saveToDatabase" />
          <label>Save to database</label>
        </div>
      </div>

      <!-- Buttons -->
      <div class="button-group">
        <button class="btn-upload" :disabled="loading">Load CSV Data</button>
        <button type="button" class="btn-reset" @click="resetForm">Reset</button>
      </div>
    </form>

    <!-- Loading Spinner -->
    <div v-if="loading" class="loading show">
      <div class="spinner"></div>
      <p style="margin-top: 10px; color: #667eea">Processing...</p>
    </div>

    <!-- Alerts -->
    <div v-if="alert.message" :class="`alert alert-${alert.type}`">
      {{ alert.message }}
    </div>

    <!-- Results -->
    <div v-if="results" class="results-section show">
      <!-- Statistics -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-value">{{ results.statistics.total }}</div>
          <div class="stat-label">Total IP Addresses</div>
        </div>
        <div class="stat-card">
          <div class="stat-value">{{ results.statistics.original_rows }}</div>
          <div class="stat-label">Original Rows</div>
        </div>
        <div class="stat-card">
          <div class="stat-value">{{ Object.keys(results.statistics.ip_types).length }}</div>
          <div class="stat-label">IP Types</div>
          <div style="font-size:11px; margin-top:5px; opacity:0.8">
            {{ ipTypesBreakdown }}
          </div>
        </div>
        <div class="stat-card">
          <div class="stat-value">{{ results.statistics.columns.length }}</div>
          <div class="stat-label">Data Columns</div>
        </div>
      </div>

      <!-- Data Table -->
      <table v-if="results.data && results.data.length" class="data-table">
        <thead>
          <tr>
            <th v-for="col in columns" :key="col">{{ col.replaceAll('_', ' ').toUpperCase() }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(row, i) in results.data" :key="i">
            <td v-for="col in columns" :key="col">{{ formatValue(row[col]) }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

const file = ref(null);
const description = ref("");
const saveToDatabase = ref(false);
const loading = ref(false);
const results = ref(null);
const alert = ref({ type: "", message: "" });

const columns = computed(() =>
  results.value?.data?.length ? Object.keys(results.value.data[0]) : []
);

const ipTypesBreakdown = computed(() => {
  if (!results.value || !results.value.statistics.ip_types) return "";
  return Object.entries(results.value.statistics.ip_types)
    .map(([type, count]) => `${type}: ${count}`)
    .join(", ");
});

function onFileChange(e) {
  file.value = e.target.files[0];
}

async function handleSubmit() {
  loading.value = true;
  results.value = null;

  try {
    const response = await fetch("/data.json");
    const data = await response.json();
    results.value = data;
    showAlert("success", data.message || "Data loaded successfully");
  } catch (err) {
    showAlert("error", "Failed to fetch data: " + err.message);
  } finally {
    loading.value = false;
  }
}

function showAlert(type, message) {
  alert.value = { type, message };
}

function resetForm() {
  file.value = null;
  description.value = "";
  saveToDatabase.value = false;
  results.value = null;
  alert.value = { type: "", message: "" };
}

function formatFileSize(bytes) {
  if (!bytes) return "0 Bytes";
  const k = 1024;
  const sizes = ["Bytes", "KB", "MB", "GB"];
  const i = Math.floor(Math.log(bytes) / Math.log(k));
  return `${(bytes / Math.pow(k, i)).toFixed(2)} ${sizes[i]}`;
}

function formatValue(value) {
  if (value === null || value === undefined) return "-";
  if (typeof value === "object") return JSON.stringify(value);
  return value;
}
</script>

<style scoped>
/* Minimal styling from original HTML */
.container {
  max-width: 1200px;
  margin: 20px auto;
  padding: 40px;
  background: white;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

h1 { font-size: 28px; margin-bottom: 10px; color: #333; }
.subtitle { font-size: 14px; color: #666; margin-bottom: 30px; }

.file-input-wrapper { position: relative; margin-bottom: 20px; }
.file-input-wrapper input[type=file] { position: absolute; width:100%; height:100%; opacity:0; cursor:pointer; }
.file-input-label { display:flex; justify-content:center; align-items:center; padding:30px; border:2px dashed #667eea; border-radius:10px; cursor:pointer; transition:0.3s; }
.file-input-label:hover { background:#eef1ff; border-color:#764ba2; }

.file-info { background:#e8f5e9; padding:15px; border-radius:8px; margin-top:10px; }

.form-group textarea { width:100%; padding:12px; border-radius:8px; border:1px solid #ddd; resize:vertical; }

.checkbox-group { display:flex; gap:20px; margin-bottom:20px; flex-wrap:wrap; }
.checkbox-item { display:flex; align-items:center; }
.checkbox-item input[type=checkbox] { width:18px; height:18px; margin-right:8px; cursor:pointer; }

.button-group { display:flex; gap:10px; margin-top:20px; }
.btn-upload { background: #667eea; color:white; padding:12px; border:none; border-radius:8px; cursor:pointer; flex:1; }
.btn-reset { background:#f5f5f5; color:#333; padding:12px; border:none; border-radius:8px; cursor:pointer; flex:1; }

.alert { padding:15px; border-radius:8px; margin:20px 0; }
.alert-success { background:#e8f5e9; color:#2e7d32; border:1px solid #4caf50; }
.alert-error { background:#ffebee; color:#c62828; border:1px solid #f44336; }

.stats-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:15px; margin-bottom:20px; }
.stat-card { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color:white; padding:20px; border-radius:12px; text-align:center; }
.stat-value { font-size:32px; font-weight:bold; margin-bottom:5px; }
.stat-label { font-size:14px; opacity:0.9; }

.data-table { width:100%; border-collapse:collapse; margin-top:20px; }
.data-table th { background:#667eea; color:white; padding:15px; text-align:left; }
.data-table td { padding:12px 15px; border-bottom:1px solid #eee; }

.loading { display:flex; flex-direction:column; align-items:center; margin:20px 0; }
.spinner { border:3px solid #f3f3f3; border-top:3px solid #667eea; border-radius:50%; width:40px; height:40px; animation:spin 1s linear infinite; }
@keyframes spin { 0%{transform:rotate(0deg);} 100%{transform:rotate(360deg);} }
</style>
