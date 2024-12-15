# Key Components

### 🖼️ **QuizGraphView**
A custom `GraphView` designed for creating and managing quiz nodes.

---

### 🧩 **Node Types**
- **StartNode:** Marks the starting point of the quiz flow.
- **MultipleChoiceNode:** Handles multiple-choice question logic.
- **TrueFalseNode:** Manages true/false question logic.

---

### 🔧 **BaseQuestionNode**
A foundational node that includes common quiz attributes such as:
- **Question Text**
- **Category**
- **Difficulty**

---

### 🕹️ **RuntimeQuizLogic**
- Loads the quiz dynamically from a JSON file at runtime.
- Manages question progression and checks answers for accuracy.

---

### 💻 **QuizUIManager**
Responsible for handling the user interface:
- Displays questions and answer options.
- Manages the timer.
- Shows the results screen upon completion.

---

### 📊 **StudentPerformanceAnalytics**
Tracks and records important metrics:
- Number of attempts.
- Scores achieved.
- Time taken for each quiz.
