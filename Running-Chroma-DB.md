mkdir C:\AI\chromadb
cd C:\AI\chromadb

python -m venv venv


.\venv\Scripts\activate

We'll use BeautifulSoup because Azure DevOps descriptions can contain HTML.

pip install chromadb requests beautifulsoup4

POSTMAN:

https://dev.azure.com/olakara/VectorPOC/VectorPOC%20Team/_apis/wit/wiql?api-version=7.1

{
  "query": "SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType] FROM WorkItems WHERE [System.TeamProject] = 'VectorPOC' AND [System.WorkItemType] = 'User Story' ORDER BY [System.Id]"
}

GET individual work item:

https://dev.azure.com/olakara/VectorPOC/_apis/wit/workitems/842?api-version=7.1

url:
https://dev.azure.com/olakara/VectorPOC/_apis/wit/workitems/842?fields=System.Id,System.Title,System.Description,System.State,System.Tags,System.AssignedTo,System.AreaPath,System.IterationPath&api-version=7.1

work item batch:
https://dev.azure.com/olakara/VectorPOC/_apis/wit/workitemsbatch?api-version=7.1
body:
{
    "ids": [
        842
    ],
    "fields": [
        "System.Id",
        "System.Title",
        "System.Description",
        "System.State",
        "System.Tags",
        "System.AssignedTo",
        "System.AreaPath",
        "System.IterationPath"
    ]
}

chroma db heartbeat check:
http://localhost:8000/api/v2/heartbeat

