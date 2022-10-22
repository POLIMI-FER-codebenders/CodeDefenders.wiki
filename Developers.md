<h1>Testing local changes</h1>

We will describe how to test changes made to local code using docker (based on [official documentation](https://github.com/POLIMI-FER-codebenders/CodeDefenders/blob/master/docs/Docker.md))


Prerequisites:
* repository cloned locally
* installed [docker engine](https://docs.docker.com/engine/install/) 

Steps:
1. Create new branch before making changes to the code
2. Make changes to the code
3. Position yourself in root of the code repository
4. Run docker build: `docker build --file ./docker/Dockerfile --tag codedefenders/codedefenders:dev .` (you can define tag "dev" as you wish)
5. After the build is finished (successfully), position yourself in docker/ directory
6. Update .env file with codedefenders version that you are using ("dev")
7. Bring up containers with: `docker compose up`
8. App should be listening on `localhost:8080`
9. When you are done with testing run: `docker compose down` (if you want to clear data add `--volumes` flag)




<h1>Contributing your changes</h1>
Prerequisites:

* (optional) 2FA enabled
* (optional) set up [verified commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification) ([GPG](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#gpg-commit-signature-verification))

Steps:
1. Commit (& sign) your changes
2. Push commits to remote branch
3. Open pull request
4. Add other team member(s) as reviewers
5. Collaborate
6. Merge PR
7. Delete branch