### List tasks

### URL
http://localhost/boards/{boardId}/lists/{listId}/tasks/

### Http Method
GET

### Headers

None.

### Http Status Codes

None.

### Request
- Request
```bash
curl -X GET http://localhost/boards/5a9441f747845e001c5e47d3/lists/5a9441f747845e001c5e47d3/tasks/
```
- Response
```json
{
  "tasks": [
      {
        "taskId": "5ae5be163f149378e52f7e35",
        "title": "updated title",
        "description": "Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response",
        "status": false,
        "points": 17
      },
      {
        "taskId": "5ae5be163f149378e52f7e35",
        "title": "updated title",
        "description": "Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response",
        "status": false,
        "points": 17
      },
      {
        "taskId": "5ae5be163f149378e52f7e35",
        "title": "updated title",
        "description": "Create action for listing subtasks inside controller, verify parent tasks exist and return the given subtasks with right REST response",
        "status": false,
        "points": 17
      }
  ]
}
```
