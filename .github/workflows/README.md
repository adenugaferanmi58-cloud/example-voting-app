# Vote App Docker Image Check

This is my pull request check for the vote app in the Example Voting App. It builds the Docker image and makes sure the app really runs, not just that the build passes.

The workflow file is `vote-image-smoke-test.yaml` in this same folder.

## What the check does

Every time I open a pull request, push a new commit to it, or reopen it, GitHub runs these steps:

1. Gets the code from the pull request.
2. Builds the image from `./vote/Dockerfile`, using the `./vote` folder as the build context. I did not write a new Dockerfile, and nothing is pushed anywhere.
3. Starts a container from the new image and maps port 80 inside the container to port 8080 on the runner.
4. Sends a request to `http://127.0.0.1:8080/` every 2 seconds, for up to 60 seconds, because the app needs a few seconds to start.
5. Passes only if it gets HTTP 200.

Green check: the image builds, the container starts, and the home page answers with 200.
Red check: the build failed, the container crashed, or no 200 came back within 60 seconds. A connection error or any other status code counts as a failure.

If it fails, the workflow prints the container status and logs so I can see why, then removes the container. The container is removed whether the check passes or fails.

## Safety

- The workflow only has `contents: read` permission.
- It uses no secrets.
- It never pushes or deploys the image.
- It uses `pull_request`, not `pull_request_target`.

## How to run it again

- On GitHub: push a new commit to the branch, or open the pull request, click Checks, then Re-run jobs.
- On a computer with Docker:

```bash
docker build -f ./vote/Dockerfile -t vote-smoke:local ./vote
docker run -d --name vote-smoke -p 8080:80 vote-smoke:local
curl -i http://127.0.0.1:8080/
docker logs vote-smoke
docker rm -f vote-smoke
```

## One limitation

This only checks that the home page loads. Opening `/` does not use Redis, so the check would still pass if voting is broken, if Redis is unreachable, or if the other parts of the app (worker, result, database) have problems. It also only builds for `linux/amd64`.

## Problems I ran into

No problems with the app or the Dockerfile. In the passing run, the first request returned HTTP 000 (connection refused) because the app was still starting. The second request, 2 seconds later, returned HTTP 200. This is why the check retries for up to 60 seconds instead of sending one request. I made no changes to the application.

## Tested versions

| Item | Value |
|---|---|
| Baseline commit | `63e9150ca17af4ed05880d4245e486481f73fcb4` |
| Commit the check passed on | `1cfde2a26328c80cab9a62a8f92dff7f30c8f3f7` |
| Runner | `ubuntu-24.04` (GitHub-hosted) |
| Docker version | `28.0.4` |
| Pull request link | https://github.com/adenugaferanmi58-cloud/example-voting-app/pull/1 |