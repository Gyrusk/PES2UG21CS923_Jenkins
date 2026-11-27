<div align="center">

# 🏗️ Jenkins CI Pipeline for C++

### Build, break, recover: a hands-on Jenkins lab.

![Jenkins](https://img.shields.io/badge/Jenkins-pipeline-D24939?logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-jenkins%3Alts-2496ED?logo=docker&logoColor=white)
![C++](https://img.shields.io/badge/C++-g%2B%2B-00599C?logo=cplusplus&logoColor=white)

</div>

---

A DevOps lab that runs **Jenkins in Docker** (with `g++` and `make` installed) and drives a **declarative pipeline** that builds a C++ program. The `Jenkinsfile` deliberately introduces a compiler error to demonstrate how pipeline failures are caught and handled in the `post { failure { … } }` block.

## 🚀 Try it

```bash
docker build -t jenkins-cpp Dockerfile/
docker run -p 8080:8080 jenkins-cpp
```

Open Jenkins at `http://localhost:8080`, create a Pipeline job pointing at this repository, and run it.

## 📁 Files

| Path | Purpose |
|---|---|
| `Jenkinsfile` | Declarative pipeline with a failure-handling stage |
| `Dockerfile/` | Jenkins LTS image with g++ and make |
| `main/` | C++ source and Makefile |