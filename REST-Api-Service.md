Routes:

Endpoint | Route | GET | POST | PUT | DELETE
-------- | ----- | --- | ---- | --- | ------
User | /rest/users | `List<UserDTO>` (200) | `Location` (201) | (404) | (404)
User/Id | /rest/users/{userId} | `UserDTO` (200) | (404) | updated (204) | deleted (204) 
Board | /rest/boards | `List<BoardDTO>` (200) | `Location` (201) | (404) | (404)
Board/Id | /rest/boards/{boardId} | `BoardDTO` (200) | (404) | updated (204) | deleted (204)
Board/State | /rest/boards/{boardId}/states | `List<StateDTO>` (200) | `Location` (201) | (404) | (404)
Board/State/Id | /rest/boards/{boardId}/states/{stateId} | `StateDTO` (200) | (404) | updated (204) | deleted (204)
Board/Story | /rest/boards/{boardId}/stories | `List<StoryDTO>` (200) | `Location` (201) | (404) | (404)
Board/Story/Id | /rest/boards/{boardId}/stories/{storyId} | `StoryDTO` (200) | (404) | updated (204) | deleted (204)
Board/Story/Task | /rest/boards/{boardId}/stories/{storyId}/tasks | `List<TaskDTO>` (200) | `Location` (201) | (404) | (404) 
Board/Story/Task/Id | /rest/boards/{boardId}/stories/{storyId}/tasks/{taskId} | `TaskDTO` (200) | (404) | updated (204) | deleted (204)