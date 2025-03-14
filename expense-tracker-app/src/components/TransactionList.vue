<template>
    <div class="card p-3 mt-3">
      <h2 class="text-center">Transaction list</h2>
  
      <div class="mb-3">
        <select v-model="filterType" class="form-select">
          <option value="all">All</option>
          <option value="income">Income</option>
          <option value="expense">Expense</option>
        </select>
      </div>
  
      <table class="table table-bordered text-center">
        <thead class="table-dark">
          <tr>
            <th>Title</th>
            <th>Amount</th>
            <th>Type</th>
            <th>Action</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(transaction, index) in filteredTransactions" :key="index">
            <td>{{ transaction.title }}</td>
            <td :class="amountClass(transaction)">{{ transaction.amount }} ৳</td>
            <td class="text-uppercase">{{ transaction.type }}</td>
            <td>
              <button class="btn btn-danger btn-sm" @click="deleteTransaction(index)">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>
  
      <p v-if="filteredTransactions.length === 0" class="text-center text-muted">📌 No transactions have been recorded yet.</p>
    </div>
  </template>
  
  <script setup>
  import { ref, computed, onMounted, watch } from 'vue';
  
  const transactions = ref([]);
  
  onMounted(() => {
    const savedTransactions = localStorage.getItem('transactions');
    if (savedTransactions) {
      transactions.value = JSON.parse(savedTransactions);
    }
  });
  
  const filterType = ref("all");
  const filteredTransactions = computed(() => {
    if (filterType.value === "all") return transactions.value;
    return transactions.value.filter(t => t.type === filterType.value);
  });
  
  const amountClass = (transaction) => ({
    'text-success fw-bold': transaction.type === "income",
    'text-danger fw-bold': transaction.type === "expense",
    'fw-bolder': transaction.amount >= 500
  });
  
  const deleteTransaction = (index) => {
    transactions.value.splice(index, 1);
    updateLocalStorage();
  };
  
  const updateLocalStorage = () => {
    localStorage.setItem('transactions', JSON.stringify(transactions.value));
  };
  
  watch(transactions, updateLocalStorage, { deep: true });
  </script>
  