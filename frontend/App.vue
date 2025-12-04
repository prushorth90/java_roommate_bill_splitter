<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const expenses = ref([]);
const newExpense = ref({ description: '', amount: 0, payerName: '' });

// Load data from Java Backend
const fetchExpenses = async () => {
  try {
    const response = await axios.get('http://localhost:8080/api/expenses');
    expenses.value = response.data;
  } catch (error) {
    console.error("Could not connect to backend:", error);
  }
};

// Send data to Java Backend
const addExpense = async () => {
  await axios.post('http://localhost:8080/api/expenses', newExpense.value);
  newExpense.value = { description: '', amount: 0, payerName: '' }; // Reset form
  fetchExpenses(); // Refresh list
};

onMounted(() => {
  fetchExpenses();
});
</script>

<template>
  <div class="container">
    <h1>RoomieSync 🏠</h1>
    
    <div class="card">
      <h2>Add Expense</h2>
      <input v-model="newExpense.description" placeholder="What was it? (e.g. Pizza)" />
      <input v-model="newExpense.payerName" placeholder="Who paid?" />
      <input v-model="newExpense.amount" type="number" placeholder="Amount" />
      <button @click="addExpense">Add Bill</button>
    </div>

    <div class="card">
      <h2>Recent Bills</h2>
      <ul>
        <li v-for="expense in expenses" :key="expense.id">
          <strong>{{ expense.payerName }}</strong> paid ${{ expense.amount }} for {{ expense.description }}
        </li>
      </ul>
    </div>
  </div>
</template>

<style>
.container { max-width: 600px; margin: 0 auto; font-family: sans-serif; }
.card { background: #f4f4f4; padding: 20px; margin-bottom: 20px; border-radius: 8px; }
input { display: block; margin: 10px 0; padding: 10px; width: 100%; }
button { background: #42b883; color: white; border: none; padding: 10px 20px; cursor: pointer; }
</style>