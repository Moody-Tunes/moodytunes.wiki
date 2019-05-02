Sometimes during testing or development we'll need to interface with celery's system. This guide will document the steps for managing celery's queue.

### Inspect Celery Queue

To see the tasks currently in the queue, you can run the following set of commands from a django shell:

```python

>>> from celery.task.control import inspect
>>> inspector = inspect()
>>> inspector.scheduled()
```

This will return a dictionary of queues with lists of dictionaries of tasks currently queued for the worker.

### Clear Tasks From Queue

To clear all tasks currently in the queue, you can run the following command from the command line

`> celery -A mtdj purge`

This will purge all currently queued tasks from the worker for the project.