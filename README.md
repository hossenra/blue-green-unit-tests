# Blue-Green Deployment with Unit Tests (Flask + MySQL + Docker + Jenkins)

Student attendance app used to practise a CI/CD pipeline: unit tests run inside a
Docker test stage, the image is pushed to Docker Hub only if tests pass, and the
new version is deployed blue-green behind Nginx (zero downtime, instant rollback).

The app code comes from a DevOps course exercise; the pipeline, fixes and docs are my own work.
