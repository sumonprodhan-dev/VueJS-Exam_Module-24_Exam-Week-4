<template>
  <div class="container mt-4">
    <h1 class="text-center text-primary">💰 Expense tracker app</h1>

    <Summary />
    <AddTransaction @transaction-added="handleTransactionAdded" />
    <TransactionList :transactions="transactions" @transaction-deleted="handleTransactionDeleted" />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import AddTransaction from './components/AddTransaction.vue';
import TransactionList from './components/TransactionList.vue';
import Summary from './components/Summary.vue';

const transactions = ref([]);

onMounted(() => {
  const savedTransactions = localStorage.getItem('transactions');
  if (savedTransactions) {
    transactions.value = JSON.parse(savedTransactions);
  }
});

const handleTransactionAdded = (transaction) => {
  transactions.value.push(transaction);
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};

const handleTransactionDeleted = (index) => {
  transactions.value.splice(index, 1);
  localStorage.setItem('transactions', JSON.stringify(transactions.value));
};
</script>
