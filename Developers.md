<h1>Testing local changes</h1>

We will describe how to test changes made to local code using docker (based on [official documentation](https://github.com/POLIMI-FER-codebenders/CodeDefenders/blob/master/docs/Docker.md))


Prerequisites:
* code cloned locally
* installed [docker engine](https://docs.docker.com/engine/install/) 

1. Create new branch before making changes to the code
2. Make changes to the code
3. Position yourself in root of the code repository
4. Run docker build: `docker build --file ./docker/Dockerfile --tag codedefenders/codedefenders:dev .` (you can define tag "dev" as you wish)
5. After the build is finished (successfully), position yourself in docker/ directory
6. Update .env file with codedefenders version that you are using ("dev")
7. Bring up containers with: `docker compose up`
8. App should be listening on `localhost:8080`
9. When you are done with testing run: `docker compose down` (if you want to clear data add `--volumes` flag)
