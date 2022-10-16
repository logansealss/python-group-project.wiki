```
{
    session: {}
    tasks: {    
        lists: {
            <listId>: {
                name: <string>
                taskCount: <int>
            }
        }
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
        tags: {
            <tagId>: {
                id: <int>,
                tag: <string>
                color: <string>
            }
        }
    }
}
```