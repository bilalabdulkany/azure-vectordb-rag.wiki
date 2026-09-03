PS D:\opt\AI\ChromaDB> python search_story.py       

-----------------------------
Result #1
Distance: 0.58751285
Title: Display New Employee Form

Description:
As an user when I click on New button, I want to see the New Employee Form so that I can enter details of the new employee.
Metadata: {'iteration_path': 'VectorPOC', 'work_item_type': 'User Story', 'assigned_to': 'Abdel Raoof', 'state': 'New', 'area_path': 'VectorPOC', 'work_item_id': 842}
PS D:\opt\AI\ChromaDB> python .\rag_test.py
Generating question embedding...
Searching ChromaDB...

Sending context to Qwen...

============================================================
QUESTION
============================================================
How can I create a new employee?

============================================================
RETRIEVED CONTEXT
============================================================
--- Requirement 1 ---

Work Item ID: 842
Title: None
State: New

Title: Display New Employee Form

Description:
As an user when I click on New button, I want to see the New Employee Form so that I can enter details of the new employee.

============================================================
QWEN ANSWER
============================================================
The available requirements do not provide enough information to answer how to create a new employee. 

**Explanation**:  
The provided Azure DevOps requirement (Work Item ID: 842) only describes the *display* of the New Employee Form when a user clicks the "New" button. It does not specify:  
- How the form is submitted or validated  
- How employee details are saved or processed to create a new employee  
- Any backend steps, workflows, or conditions required for creation  

The requirement focuses solely on the user interface step (showing the form), not the full creation process. Therefore, the context lacks sufficient details to answer the user's question about *how* to create a new employee.