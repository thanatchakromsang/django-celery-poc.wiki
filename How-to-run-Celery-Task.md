### How to Start Service

* Run `./dev start_services` to start containers.

### How to Create Celery Task
* ./dev shell
* Type the code below:

```python
from tasks.tasks import debug_task
debug_task.apply_async()
````
We can apply queue parameter to apply_async
depending on online worker (queue_a, queue_b, queue_c)

### Example

```python
from tasks.tasks import debug_task
debug_task.apply_async(queue='queue_a')
````

### How to Check

- Debug task will be shown in `localhost:5555` with task detail.

### Flower

#### Local:

* Username: prontotools
* Password: 12345
* URL: localhost:5555
