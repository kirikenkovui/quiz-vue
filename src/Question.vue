<script setup>
const props = defineProps({
    question: Object,
    checkedAnswers: Boolean,
});

const emit = defineEmits(["selectedAnswer", "addPoint"]);
</script>

<template>
    <h2 id="question">{{ question.question }}</h2>

    <div class="answers">
        <button
            v-for="(answer, index) in question.answers"
            :key="index"
            @click="emit('selectedAnswer', answer)"
            :class="{
                selected: answer === question.selected_answer,
                correct: checkedAnswers && answer === question.correct_answer,
                incorrect: checkedAnswers && answer !== question.correct_answer,
            }"
            :disabled="checkedAnswers"
        >
            <div>
                <span>
                    <template v-if="index === 0"> A </template>
                    <template v-else-if="index === 1"> B </template>
                    <template v-else-if="index === 2"> C </template>
                    <template v-else> D </template>
                    )
                </span>
                {{ answer }}
            </div>
        </button>
    </div>
</template>

<style scoped>
h2 {
    height: 60px;
}

.answers {
    display: flex;
    flex-direction: column;
    max-width: 400px;
    height: auto;
    width: 60%;
    margin: 2rem 0;
}
.answers button {
    text-align: start;
    border: none;
    background-color: rgb(170, 170, 170);
    border-radius: 5px;
    width: 100%;
    height: 100%;
    font-size: 1.5rem;
    margin: 0.3rem 0;
}
.answers div {
    text-align: center;
}
.selected {
    background-color: yellow;
    color: rgb(230, 30, 40);
}
.correct {
    color: green;
}
.correct .selected {
    color: yellow;
}
#question {
    font-size: 1.5rem;
    display: flex;
    justify-content: center;
    align-items: center;
}
</style>
