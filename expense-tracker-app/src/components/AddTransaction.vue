<template>
    <div class="card p-3 mt-3">
      <h2 class="text-center">Add new transaction</h2>
      
      <form @submit.prevent="addTransaction">
        <div class="mb-3">
          <input v-model="title" type="text" class="form-control" placeholder="Enter a title" />
        </div>
        
        <div class="mb-3">
          <input v-model.number="amount" type="number" class="form-control" placeholder="Enter the amount" />
        </div>
  
        <div class="mb-3">
          <select v-model="type" class="form-select">
            <option value="income">Income</option>
            <option value="expense">Expense</option>
          </select>
        </div>
  
        <button type="submit" class="btn btn-primary w-500">Add</button>
      </form>
  
      <p v-if="errorMessage" class="text-danger mt-2 text-center">{{ errorMessage }}</p>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue';
  
  const title = ref('');
  const amount = ref('');
  const type = ref('income');
  const errorMessage = ref('');
  
  const transactions = ref([]);
  
  const addTransaction = () => {
    if (!title.value || amount.value <= 0) {
      errorMessage.value = "⚠️ Please enter a valid title and amount.";
      return;
    }
  
    const newTransaction = {
      title: title.value,
      amount: amount.value,
      type: type.value
    };
  
    transactions.value.push(newTransaction);
    updateLocalStorage();
  
    title.value = '';
    amount.value = '';
    type.value = 'income';
    errorMessage.value = '';
  };
  
  const updateLocalStorage = () => {
    localStorage.setItem('transactions', JSON.stringify(transactions.value));
  };
  </script>
  