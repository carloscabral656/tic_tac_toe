<template>
  <main class="container">
    <div class="matrix">
      <div class="line" v-for="(row, i) in matrix" :key="i">
        <div
          class="item"
          :class="{
            'x-option': cell === Option.X,
            'circle-option': cell === Option.CIRCLE,
          }"
          v-for="(cell, j) in row"
          :key="j"
          @click="toggle(i, j)"
        >
          <template v-if="cell === Option.CIRCLE">
            <Circle :size="48" />
          </template>
          <template v-else-if="cell === Option.X">
            <X :size="48" />
          </template>
        </div>
      </div>
    </div>
  </main>
</template>

<script setup lang="ts">
import { reactive, ref } from "vue";
import { Circle, X } from "lucide-vue-next";

const Option = {
  EMPTY: 0,
  CIRCLE: 1,
  X: 2,
} as const;

type Option = (typeof Option)[keyof typeof Option];

const matrix = reactive<Option[][]>([
  [Option.EMPTY, Option.EMPTY, Option.EMPTY],
  [Option.EMPTY, Option.EMPTY, Option.EMPTY],
  [Option.EMPTY, Option.EMPTY, Option.EMPTY],
]);

const currentOption = ref<Option>(Option.CIRCLE);

function toggle(i: number, j: number) {
  if (matrix[i] && matrix[i][j] !== undefined) {
    if (matrix[i][j] != Option.EMPTY) return;

    matrix[i][j] = currentOption.value;
    verifyIfTheGameHasAWinner();
    toogleCurrentOption();
  }
}

function toogleCurrentOption() {
  if (currentOption.value === Option.CIRCLE) {
    currentOption.value = Option.X;
  } else {
    currentOption.value = Option.CIRCLE;
  }
}

function verifyIfTheGameHasAWinner() {
  for (let i = 0; i < 3; i++) {
    const row = matrix[i];
    if (!row) continue;

    if (
      row[0] !== Option.EMPTY &&
      row[0] &&
      row[0] === row[1] &&
      row[1] === row[2]
    ) {
      alertWinner(row[0]);
      return;
    }
  }

  for (let j = 0; j < 3; j++) {
    const col0 = matrix[0]?.[j];
    const col1 = matrix[1]?.[j];
    const col2 = matrix[2]?.[j];
    if (col0 && col0 === col1 && col1 === col2) {
      alertWinner(col0);
      return;
    }
  }

  const d1 = matrix[0]?.[0];
  if (d1 && d1 === matrix[1]?.[1] && d1 === matrix[2]?.[2]) {
    alertWinner(d1);
    return;
  }

  const d2 = matrix[0]?.[2];
  if (d2 && d2 === matrix[1]?.[1] && d2 === matrix[2]?.[0]) {
    alertWinner(d2);
    return;
  }

  const isDraw = matrix.flat().every((cell) => cell !== Option.EMPTY);
  if (isDraw) {
    alert("Empate!");
    resetGame();
  }
}

function alertWinner(option: Option) {
  const winner = option === Option.CIRCLE ? "Círculo (O)" : "X";
  alert(`${winner} venceu!`);
  resetGame();
}

function resetGame() {
  for (let i = 0; i < 3; i++) {
    const row = matrix[i];
    if (!row) continue;
    for (let j = 0; j < 3; j++) {
      row[j] = Option.EMPTY;
    }
  }
  currentOption.value = Option.CIRCLE;
}
</script>

<style scoped>
.container {
  width: 100w;
  height: 100vh;
  background-color: #181818;
  display: flex;
  align-items: center;
  justify-content: center;
}

.matrix {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.line {
  display: flex;
  gap: 1rem;
}

.item {
  width: 6rem;
  height: 6rem;
  background-color: rgb(15, 15, 15);
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 0.5rem;
  color: white;
}

.x-option {
  background-color: red;
}

.circle-option {
  background-color: blue;
}
</style>
