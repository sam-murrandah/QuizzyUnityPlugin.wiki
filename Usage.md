### Installation

1. **Import the Plugin:**  
   Place the `QuizzyPlugin` folder into your `Assets/` directory.
   
2. **UI Dependencies:**  
   Ensure TextMeshPro is imported for full UI compatibility.
   
3. **Open the Editor:**  
   Navigate to `Tools > Quizzy Graph Editor` to begin creating your quiz.

---

### Creating a Quiz

1. **Launch the Editor:**  
   Go to `Tools > Quizzy Graph Editor`.

2. **Add Questions:**  
   - Right-click on the graph canvas and select `MultipleChoiceNode` or `TrueFalseNode`.  
   - Complete all relevant fields: **Question Text**, **Answers**, **Category**, **Difficulty**, and **PointValue**.  
   - If desired, set a **TimeLimit**.

3. **Connect Nodes:**  
   Click and drag from an output port (e.g., "Answer 1") to another node’s input port to define your quiz flow and branching logic.

4. **Customise Appearance:**  
   Switch to the "Settings" tab to adjust node colours. These preferences persist, ensuring a consistent and personalised editor environment.

5. **Save Your Work:**  
   Click **"Save"** in the toolbar to export the quiz as a `.json` file.

---

### Running the Quiz at Runtime

1. **Scene Setup:**  
   In your scene, add a `QuizRunner` GameObject. Assign:  
   - `quizJsonFilePath` to the exported `.json` file.  
   - `analytics` to a `StudentPerformanceAnalytics` asset (create via `Create > Quizzy > Student Performance Analytics`).

2. **UI Integration:**  
   Drag the `QuizUIManager` prefab into the scene and assign it to `QuizRunner.uiManager`.

3. **Test and Play:**  
   Press **Play**. The quiz will load, present questions, track user answers, and record analytics upon completion.

---

### Student Performance Analytics

1. **Automatic Tracking:**  
   Each quiz attempt is recorded in `StudentPerformanceAnalytics`, capturing scores, attempts, and time taken.

2. **Accessing Data:**  
   Review attempts and scores via the Inspector or by retrieving `analytics.studentPerformances` in code.

3. **Exporting Results:**  
   Use `analytics.SaveAnalytics()` to serialize performance data to JSON, enabling further analysis or backup. (Not in current run time build)

---