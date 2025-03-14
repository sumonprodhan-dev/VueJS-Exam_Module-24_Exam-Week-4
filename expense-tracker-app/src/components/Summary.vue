<template>
    <div class="card shadow p-4 mt-4 text-center">
      <h2>📊 Summary</h2>
      
      <div class="d-flex justify-content-between mt-3 summary-container">
        <div class="summary-box bg-success">
          <h5>Total income</h5>
          <h3>{{ totalIncome }} ৳</h3>
        </div>
  
        <div class="summary-box bg-danger">
          <h5>Total cost</h5>
          <h3>{{ totalExpense }} ৳</h3>
        </div>
      </div>
  
      <div class="mt-4 balance-box" :class="balanceClass">
        <h4>Current balance</h4>
        <h2>{{ totalBalance }} ৳</h2>
      </div>
    </div>
  </template>
  
  <script setup>
  import { computed, ref, onMounted } from 'vue';
  
  const transactions = ref([]);
  
  onMounted(() => {
    const savedTransactions = localStorage.getItem('transactions');
    if (savedTransactions) {
      transactions.value = JSON.parse(savedTransactions);
    }
  });
  
  const totalIncome = computed(() => {
    return transactions.value.filter(t => t.type === "income").reduce((sum, t) => sum + t.amount, 0);
  });
  
  const totalExpense = computed(() => {
    return transactions.value.filter(t => t.type === "expense").reduce((sum, t) => sum + t.amount, 0);
  });
  
  const totalBalance = computed(() => totalIncome.value - totalExpense.value);
  
  const balanceClass = computed(() => ({
    'text-success balance-box': totalBalance.value >= 0,
    'text-danger balance-box': totalBalance.value < 0
  }));
  </script>
  
  <style scoped>
  .card {
    border-radius: 12px;
  }
  
  .summary-container {
    display: flex;
    justify-content: space-around;
  }
  
  .summary-box {
    padding: 15px;
    border-radius: 12px;
    color: white;
    text-align: center;
    width: 40%;
    box-shadow: 2px 2px 10px rgba(0, 0, 0, 0.1);
  }
  
  .balance-box {
    padding: 15px;
    border-radius: 12px;
    font-weight: bold;
    box-shadow: 2px 2px 10px rgba(0, 0, 0, 0.1);
  }
  </style>
  