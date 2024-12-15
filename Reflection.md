## Development Challenges

* Integrating GraphView and custom nodes was initially complex due to limited documentation.
* Handling GUIDs and edges for saving/loading required numerous refactors and reworks.
* UI layouts for runtime quiz and results screen took much longer than initially expected.
## Lessons Learned

* Iterative testing made it easier to various issues.
* Using events and clear data structures (QuizData, BaseQuestionNodeData) simplified runtime logic.
* Abandoning over-ambitious features (like blueprint-style groups and extensive customisation) keeps the tool focused and stable.