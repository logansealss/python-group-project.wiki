```
{
    session: {}
    tasks: {    
        allTasks: {
            <taskId>: {
                 name: <string>
                 complete: <boolean>
                 priority: <int>
                 startDate: <datetime>
                 dueDate: <datetime>
                 duration: <int:minutes>
                 list: <int>
            }
        }
        singleTask:{
            id: <int>
            name: <string>
            complete: <boolean>
            priority: <int>
            startDate: <datetime>
            dueDate: <datetime>
            duration: <int:minutes>
            list: <listId>
            notes: <string>
        }
    }
    lists: {
        <listId>: {
            id: <int>
            name: <string>
            taskCount: <int>
        }
    }
    tags: {
        <tagId>: {
            id: <int>,
            name: <string>
            color: <string>
        }
    }
}
```