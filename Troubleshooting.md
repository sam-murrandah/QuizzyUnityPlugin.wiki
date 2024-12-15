## Troubleshooting Guide

### Common Issues and Fixes

---

### **Edges Not Connecting or Missing**
- Ensure all nodes have unique GUIDs.
- Re-save the graph to ensure edges are properly recorded.
- Check if nodes are connected to valid input/output ports.

---

### **Quiz Not Loading at Runtime**
- **File Path**: Confirm that `quizJsonFilePath` is correct and points to an existing file.
- **Missing Nodes/Edges**: Check the console for errors about missing nodes or broken edges.
- **Node Placement**: Verify that the StartNode exists and is properly connected to other nodes.

---

### **UI Not Displaying Correctly**
- **UI Manager References**:
  - Ensure `QuizUIManager` fields (`questionText`, `answersContainer`, `timerText`, `resultsPanel`, etc.) are assigned in the inspector.
- **Prefabs**:
  - Verify that layout groups and `ContentSizeFitter` components in UI prefabs are correctly configured.
- **Scaling**:
  - Check canvas settings for proper scaling when running on different resolutions or platforms.

---

### **Analytics Not Updating**
- **Asset Assignment**: Ensure that a `StudentPerformanceAnalytics` asset is assigned to the `QuizRunner`.
- **Flow**:
  - Confirm that the quiz actually presented questions and recorded attempts.
  - Check for errors during quiz runtime that might prevent analytics from being updated.

---

### **Export Errors (CSV/JSON)**
- Ensure the file path is accessible and writable.
- Verify the data being recorded (e.g., scores, time taken, and attempt dates) is not null or malformed.
- Check for console errors when exporting to CSV or JSON.

---

### **Visual Glitches in Node Editor**
- **Stylesheet Issues**:
  - Confirm that `QuizGraphStyles.uss` is in the correct `Resources` folder.
  - Check for syntax errors or unsupported properties in the USS file.
- **Missing Nodes**:
  - If nodes are missing on reload, ensure the `SaveGraph` method properly serialises all node attributes.

---

### **Performance Issues**
- For large quizzes, ensure the graph does not have unnecessary or duplicate edges.
- Use Unity's Profiler to identify bottlenecks in runtime execution.

---

By addressing these common issues, you can ensure the **Quizzy Plugin** runs smoothly both in the editor and at runtime. If problems persist, double-check the plugin's setup or refer to the Unity documentation for related features.
