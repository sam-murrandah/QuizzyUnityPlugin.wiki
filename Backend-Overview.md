# Backend Overview

This section provides a technical snapshot of the Quizzy Plugin’s underlying architecture, detailing the core components responsible for quiz creation, runtime execution, and data tracking.

## Key Components

### **QuizGraphView**  
`QuizGraphView` is a custom Unity Editor `GraphView` implementation used to visually construct quiz flows. It enables users to:  
- Add and connect nodes representing quiz questions and logic.  
- Save and load quiz graphs to and from JSON data files.  
- Integrate seamlessly with the Unity Editor environment for a smooth authoring experience.

---

### **Node Types**  
Quizzy employs distinct node types to represent different aspects of quiz logic:

- **StartNode:**  
  Serves as the quiz’s entry point, indicating where the runtime logic begins. Only one StartNode is permitted per quiz.

- **MultipleChoiceNode:**  
  Represents multiple-choice questions. Includes fields for multiple answers, a correct answer index, and optional time limits and point values.

- **TrueFalseNode:**  
  A simplified question node offering True/False answers. Similar to MultipleChoiceNode, it supports fields like category, difficulty, and time limits.

---

### **BaseQuestionNode**  
`BaseQuestionNode` provides a common foundation for all question nodes. It includes attributes such as:  
- **Question Text**
- **Category & Difficulty**
- **Time Limit & Point Value**
- **Explanation**

All specialised question nodes (e.g., MultipleChoiceNode, TrueFalseNode) inherit from `BaseQuestionNode`, ensuring consistency and reducing code duplication.

---

### **RuntimeQuizLogic**  
`RuntimeQuizLogic` orchestrates quiz playback at runtime. It:  
- Loads quiz data from a JSON file produced by the editor.  
- Manages question sequencing, dynamically advancing through nodes based on user input.  
- Evaluates answers for correctness, awards points, and handles branching logic for adaptive quizzes.

By abstracting away the data handling and navigation, `RuntimeQuizLogic` allows developers to focus on integrating quizzes seamlessly into gameplay or educational scenarios.

---

### **QuizUIManager**  
`QuizUIManager` manages the quiz’s user interface at runtime, including:  
- Rendering question text and answer options.  
- Updating timers and providing visual feedback when time is running out.  
- Displaying final results, including chosen and correct answers, explanations, and total scores.

This component ensures that the runtime experience remains user-friendly, accessible, and visually clear.

---

### **StudentPerformanceAnalytics**  
`StudentPerformanceAnalytics` records and stores user performance metrics, enabling data-driven insights and improvements. It tracks:  
- **Attempts:** How many times a quiz has been taken.  
- **Scores:** The cumulative or per-attempt scores achieved by the user.  
- **Time Taken:** How long users spent answering each quiz, supporting time-based difficulty adjustments or analysis.

This data can be saved and reloaded, allowing educators, designers, and developers to refine their quizzes based on real-world performance metrics.

---
