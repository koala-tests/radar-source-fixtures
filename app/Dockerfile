# Tiny long-running container used to test how Radar finds the code
# repository and commit an image was built from.
ARG BASE=busybox:1.36
FROM ${BASE}
ARG DD_GIT_REPOSITORY_URL=""
ARG DD_GIT_COMMIT_SHA=""
ENV DD_GIT_REPOSITORY_URL=${DD_GIT_REPOSITORY_URL} \
    DD_GIT_COMMIT_SHA=${DD_GIT_COMMIT_SHA}
COPY VERSION /VERSION
USER 65534
ENTRYPOINT ["sh", "-c", "cat /VERSION; while true; do sleep 3600; done"]
