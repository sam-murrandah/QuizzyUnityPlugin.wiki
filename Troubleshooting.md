## Common Issues & Fixes#

### Edges Not Connecting or Missing:
Check if GUIDs are generated and all nodes have unique GUIDs.
Re-save the graph to ensure edges are properly recorded.

### Quiz Not Loading at Runtime:
* Confirm quizJsonFilePath is correct and the file exists.
* Check console for errors about missing nodes or edges.

### UI Not Displaying Correctly:
* Verify QuizUIManager references (questionText, answersContainer, timerText, resultsPanel, etc.) are assigned.
* Check layout groups and ContentSizeFitters in UI prefabs.

### Analytics Not Updating:
* Ensure StudentPerformanceAnalytics asset is assigned to QuizRunner.
* Confirm that the quiz actually presented questions and recorded attempts.