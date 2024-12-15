### Installation:

- Place the QuizzyPlugin folder into Assets/.
- Ensure TextMeshPro is imported for UI.
- Open Tools > Quizzy Graph Editor to begin.

### Creating a Quiz:

1) Open the Editor: Tools > Quizzy Graph Editor.
2) Add Questions:
  - Right-click and add MultipleChoiceNode or TrueFalseNode.
  - Fill in Question Text, Answers, Category, Difficulty, and PointValue.
  - Set TimeLimit if needed.
3) Connect Nodes: Drag from output ports (e.g., "Answer 1") to another node’s input port. This creates branching paths.
4) Style Nodes: Switch to the "Settings" tab, update node colours, and the changes persist across sessions.
5) Save the Quiz: Click "Save" in the toolbar to export a .json file.

### Running the Quiz at Runtime:

1) Setup Scene: In a Unity scene, add a QuizRunner GameObject and assign:
  - quizJsonFilePath to the saved .json file.
  - analytics to a StudentPerformanceAnalytics asset (create one via Create > Quizzy > Student Performance Analytics).
2) Add UI Manager: Drag QuizUIManager prefab into scene. Assign it to QuizRunner.uiManager.
3) Press Play: The quiz loads, displays questions, and tracks answers. When the quiz ends, analytics are recorded.

### Student Performance Analytics:

1. After attempts, data is recorded in StudentPerformanceAnalytics.
2. Access attempts and scores through the inspector or by calling analytics.studentPerformances.
3. Optionally export to JSON using analytics.SaveAnalytics().
