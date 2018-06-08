We can assign task to a specific queue by

### Example for a task to run on specific queue

```python
from tasks.tasks import foo

foo.apply_async(queue='queue_a')
```

Task will run in a specific queue but this is not practical but can be done.

### Best practice for tasks to run on specific queue

* We begin by define task_routes in celery.py

```python
app.conf.task_routes = {
    # Give task create_random_word to a worker that receive queue_b
    'tasks.tasks.create_random_word': {
        'queue': 'queue_a'
    },
    # Give task create_random_word_long to a worker that receive queue_b
    'tasks.tasks.create_random_word_long': {
        'queue': 'queue_b'
    }
}
```

* This is how to run specific task for specific queue but we usually run tasks to a specific queue in application level

```python
app.conf.task_routes = {
    # Give every tasks in tasks.tasks to a worker that receive queue_a
    'tasks.tasks.*': {
        'queue': 'queue_a'
    },
    # Give every tasks in cpoc_web.tasks to a worker that receive queue_b
    'cpoc_web.tasks.*': {
        'queue': 'queue_b'
    }
}
```

* Periodic Tasks is the same as normal tasks
* Usually we like to have normal tasks seperated from periodic tasks for better queue management because tasks route limitation


