### Project Structure

```
celery_proof_of_concept
.
└── cpoc-web
    └── cpoc_web
        ├── cpoc_web <- default app
        └── tasks    <- task app
```

### Concept of Celery Worker and Periodic

* `./entrypoint-beat.sh` use to run Periodic Task Scheduler
* `./entrypoint-worker.sh` use to start worker by assign environment variables WORKER_QUEUE to start worker to receive task from specific queue

### Opinionated advice

* Change everything related to celery in celery.py not in settings.py

