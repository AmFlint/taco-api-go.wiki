### Delete a Task

### URL
http://localhost/boards/{boardId}/lists/{listId}/tasks/{taskId}/

### Http Method
DELETE

### Headers

None.

### Http Status Codes
- 404: Task not found

### Request
- Request
```bash
curl -X DELETE http://localhost/boards/5a9441f747845e001c5e47d3/lists/5a9441f747845e001c5e47d3/tasks/5ae5be163f149378e52f7e35
```
- Response
```json
{
  "taskId": "5ae5be163f149378e52f7e35",
  "title": "updated title",
  "description": "Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response",
  "status": false,
  "points": 17
},
```
