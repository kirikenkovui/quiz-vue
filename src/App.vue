<script setup>
import { computed, onMounted, ref } from "vue";
import Question from "@/Question.vue";
import he from "he";

const showPre = ref(false);
const showHistory = ref([]);

const questions = ref([]);
const currentQuestionIndex = ref(0);
const checkedAnswers = ref(false);
const points = ref(0);
const selectedCateg = ref("15");
const amount = ref(10);
const diff = ref("easy");
const history = ref([]);

const filteredHistory = computed(() => {
    return history.value.filter((session) => session[0].length > 0);
});

function getUrl() {
    return `https://opentdb.com/api.php?amount=${amount.value}&category=${selectedCateg.value}&difficulty=${diff.value}&type=multiple`;
}

function checkIfCorrect() {
    questions.value.forEach((block) => {
        if (block.selected_answer == block.correct_answer) {
            points.value++;
        }
    });
}

function addToHistory() {
    let allQuestions = [];
    let answers = [];
    questions.value.forEach((block) => {
        allQuestions.push([block.question]);
    });
    questions.value.forEach((block) => {
        answers.push([block.selected_answer]);
    });
    history.value.push([allQuestions, answers]);
    showHistory.value.push({ showSection: false });
}

function gen() {
    addToHistory();
    currentQuestionIndex.value = 0;
    checkedAnswers.value = false;

    fetch(getUrl())
        .then((res) => res.json())
        .then((json) => {
            if (json.response_code === 0) {
                questions.value = json.results.map((question) => {
                    question.question = he.decode(question.question);
                    question.answers = shuffle([
                        question.correct_answer,
                        ...question.incorrect_answers,
                    ]);
                    return question;
                });
            }
        });
}

onMounted(() => {
    gen();
});

const currentQuestion = computed(() => {
    return questions.value[currentQuestionIndex.value];
});

function shuffle(array) {
    let currentIndex = array.length;
    while (currentIndex !== 0) {
        let randomIndex = Math.floor(Math.random() * currentIndex);
        currentIndex--;
        [array[currentIndex], array[randomIndex]] = [
            array[randomIndex],
            array[currentIndex],
        ];
    }
    return array;
}

function checkAnswers() {
    checkIfCorrect();
    checkedAnswers.value = true;
}
</script>

<template>
    <h1 id="title">Quiz!</h1>
    <div class="all">
        <div class="left-section">
            <main v-if="questions.length > 0">
                <Question
                    :question="currentQuestion"
                    :checkedAnswers="checkedAnswers"
                    @selectedAnswer="
                        (answer) => {
                            currentQuestion.selected_answer = answer;
                        }
                    "
                    @addPoint="points++"
                />

                <div class="buttons">
                    <button
                        @click="currentQuestionIndex--"
                        :disabled="currentQuestionIndex === 0"
                        class="check-buttons"
                    >
                        <-
                    </button>

                    <div class="individual-buttons">
                        <button
                            v-for="(question, index) in questions"
                            :key="index"
                            @click="currentQuestionIndex = index"
                            :disabled="currentQuestionIndex === index"
                            class="question-button"
                            :class="{
                                selected: question.selected_answer,
                                correct:
                                    checkedAnswers &&
                                    question.selected_answer ===
                                        question.correct_answer,
                                incorrect:
                                    checkedAnswers &&
                                    question.selected_answer !==
                                        question.correct_answer,
                            }"
                        >
                            {{ index + 1 }}
                        </button>
                    </div>

                    <div class="right-buttons">
                        <button
                            @click="currentQuestionIndex++"
                            :disabled="
                                currentQuestionIndex === questions.length - 1
                            "
                            class="check-buttons"
                        >
                            ->
                        </button>
                        <button @click="checkAnswers()" class="check-button">
                            Check Answers
                        </button>
                    </div>
                </div>

                <div v-if="checkedAnswers" id="answers-count">
                    <div>Points: {{ points }}</div>
                </div>
            </main>

            <!--history-->
            <div class="quiz-container">
                <h1 style="text-align: center; margin-top: 2rem">
                    Quiz History
                </h1>

                <div v-if="filteredHistory.length === 0" class="empty-state">
                    No quiz history found.
                </div>

                <section
                    v-for="(session, sIndex) in filteredHistory"
                    :key="sIndex"
                    class="session-card"
                >
                    <h2 class="session-title">Session #{{ sIndex + 1 }}</h2>

                    <button
                        @click="
                            showHistory[sIndex].showSection =
                                !showHistory[sIndex].showSection
                        "
                        class="show-btn"
                    >
                        {{ showHistory[sIndex].showSection ? "v" : ">" }}
                    </button>

                    <div
                        v-if="showHistory[sIndex].showSection"
                        v-for="(questionData, qIndex) in session[0]"
                        :key="qIndex"
                        class="qa-block"
                    >
                        <p class="question-text">
                            <span class="label">Question:</span>
                            {{ questionData[0] }}
                        </p>

                        <p class="answer-text">
                            <span class="label">Your Answer:</span>
                            <span
                                :class="[
                                    'value',
                                    !session[1][qIndex][0] ? 'is-empty' : '',
                                ]"
                            >
                                {{ session[1][qIndex][0] || "Skipped" }}
                            </span>
                        </p>
                    </div>
                </section>
            </div>
        </div>

        <!--new quiz settings-->
        <div id="select">
            <div>
                <label>Category:</label>
                <select class="select" v-model="selectedCateg">
                    <option disabled value="">Please select one</option>
                    <option value="9">General Knowledge</option>
                    <option value="10">Entertainment: Books</option>
                    <option value="11">Entertainment: Film</option>
                    <option value="12">Entertainment: Music</option>
                    <option value="13">
                        Entertainment: Musicals &amp; Theatres
                    </option>
                    <option value="14">Entertainment: Television</option>
                    <option value="15">Entertainment: Video Games</option>
                    <option value="16">Entertainment: Board Games</option>
                    <option value="17">Science &amp; Nature</option>
                    <option value="18">Science: Computers</option>
                    <option value="19">Science: Mathematics</option>
                    <option value="20">Mythology</option>
                    <option value="21">Sports</option>
                    <option value="22">Geography</option>
                    <option value="23">History</option>
                    <option value="24">Politics</option>
                    <option value="25">Art</option>
                    <option value="26">Celebrities</option>
                    <option value="27">Animals</option>
                    <option value="28">Vehicles</option>
                    <option value="29">Entertainment: Comics</option>
                    <option value="30">Science: Gadgets</option>
                    <option value="31">
                        Entertainment: Japanese Anime &amp; Manga
                    </option>
                    <option value="32">
                        Entertainment: Cartoon &amp; Animations
                    </option>
                </select>
            </div>

            <div>
                <label>Amount:</label>
                <input
                    class="select"
                    v-model.number="amount"
                    type="number"
                    min="1"
                    max="50"
                />
            </div>

            <div>
                <label>Difficulcy:</label>
                <select class="select" v-model="diff" name="trivia_difficulty">
                    <option value="easy">Easy</option>
                    <option value="medium">Medium</option>
                    <option value="hard">Hard</option>
                </select>
            </div>
            <div class="button">
                <button class="check-button generate-btn" @click="gen">
                    Generate new
                </button>
            </div>
        </div>
    </div>

    <div class="pre-block">
        <button class="show-btn" @click="showPre = !showPre">
            {{ showPre ? "v" : ">" }}
        </button>
        <pre v-if="showPre">{{ questions }}</pre>
    </div>
</template>

<style>
html {
    font-family: sans-serif;
    width: 100%;
}
main {
    width: 80%;
    display: flex;
    flex-direction: column;
    align-items: center;
    /*float: left;*/
}
h1 {
    margin-top: 2rem;
    margin-bottom: 2rem;
}
h2 {
    margin: 0;
}
.all {
    display: flex;
    justify-content: space-around;
}
.left-section {
    display: flex;
    justify-content: space-around;
    align-items: center;
    width: 60%;
    flex-direction: column;
}
.individual-buttons {
    display: flex;
    gap: 4px;
}
.right-buttons {
    display: flex;
    margin-right: 3rem;
}
.right-buttons button {
    margin: 0 1rem;
}

.selected {
    background-color: cadetblue;
}

.selected.correct {
    background-color: greenyellow !important;
}

.correct {
    background-color: yellow;
}

.selected.incorrect {
    background-color: red;
}

.show-btn {
    border: none;
    background-color: white;
}

.question-button.incorrect {
    background-color: red;
}
.question-button {
    width: 2rem;
    height: 2rem;
    border-radius: 3px;
}
.check-button {
    background-color: greenyellow;
    border-radius: 3px;
    font-weight: 600;
}
.check-buttons {
    background-color: rgb(220, 220, 220);
    color: black;
    height: 2rem;
    width: 2rem;
    font-weight: 600;
    border-radius: 3px;
    margin: 0 1rem;
}
.quiz-container {
    width: 80%;
    font-family: sans-serif;
    color: #333;
}
.empty-state {
    text-align: center;
    padding: 40px;
    color: #888;
    border: 2px dashed #ddd;
}

.session-card {
    background: #fff;
    border: 1px solid #eee;
    border-radius: 10px;
    padding: 25px;
    margin-bottom: 30px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.session-title {
    margin: 0 0 20px 0;
    color: #2c3e50;
    border-left: 4px solid #42b983;
    padding-left: 15px;
}

.qa-block {
    padding: 15px 0;
    border-bottom: 1px solid #f9f9f9;
}

.qa-block:last-child {
    border-bottom: none;
}

.label {
    font-weight: bold;
    color: #666;
    font-size: 0.9em;
    text-transform: uppercase;
    margin-right: 8px;
}

.question-text {
    margin: 0 0 10px 0;
    font-size: 1.1em;
}

.answer-text {
    margin: 0;
}

.value {
    color: #34495e;
}

.is-empty {
    color: #e74c3c;
    font-style: italic;
}
.buttons {
    width: 100%;
    display: flex;
    justify-content: space-around;
}
.buttons button {
    border: none;
}
.generate-btn {
    height: 2rem;
    width: 6rem;
    border: none;
}
.pre-block {
    float: left;
}

#select {
    display: flex;
    flex-direction: column;
    width: 30%;
    font-size: 1.3rem;
}
#select .button {
    display: flex;
    justify-content: center;
    align-items: center;
}

.select {
    border: none;
    background-color: rgb(220, 220, 220);
    padding: 0.3rem;
    border-radius: 0.3rem;
    margin-left: 0.5rem;
}

#title {
    font-size: 5rem;
    text-align: center;
    font-weight: bold;
}
#question {
    text-align: center;
}
#answers-count {
    font-weight: 700;
    background-color: rgb(220, 220, 220);
    padding: 0.5rem;
    margin-top: 0.3rem;
    border-radius: 0.4rem;
}
</style>
