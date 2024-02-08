## Cache Mount

* Cache mount를 사용하면 이미지를 다시 빌드할 때 새로운 것이나 변경된 패키지만을 다운로드하여 빌드 과정을 더 빠르게 한다
* Cache mount의 경로는 사용하는 패키지 매니저에 따라 달라진다

```sh
# npm
npm config ls -l | grep cache

# pip
pip cache dir

# gradle
$USER_HOME/.gradle/caches
```

### Add a cache mount

```diff
  # syntax=docker/dockerfile:1
  FROM golang:1.21-alpine AS base
  WORKDIR /src
  COPY go.mod go.sum .
- RUN go mod download
+ RUN --mount=type=cache,target=/go/pkg/mod/ \
+     go mod download -x
  COPY . .

  FROM base AS build-client
- RUN go build -o /bin/client ./cmd/client
+ RUN --mount=type=cache,target=/go/pkg/mod/ \
+     go build -o /bin/client ./cmd/client

  FROM base AS build-server
- RUN go build -o /bin/server ./cmd/server
+ RUN --mount=type=cache,target=/go/pkg/mod/ \
+     go build -o /bin/server ./cmd/server

  FROM scratch AS client
  COPY --from=build-client /bin/client /bin/
  ENTRYPOINT [ "/bin/client" ]

  FROM scratch AS server
  COPY --from=build-server /bin/server /bin/
  ENTRYPOINT [ "/bin/server" ]
```



## Bind Mount

* 도커 파일을 조금 더 최적화하려면 bind mount를 사용할 수 있다.
* bind mount는 이미지를 빌드할 때 호스트에 있는 파일을 곧바로 사용할 수 있으므로 불필요한 `COPY` 인스트럭션을 사용하지 않아도 된다.
* 만약 용량이 큰 파일을 빌드시 복사하려면 시간이 오래 걸릴 것이지만, bind mount를 사용하면 복사를 하지 않아도 되기 때문에 빌드 시간이 줄어든다.

```diff
  # syntax=docker/dockerfile:1
  FROM golang:1.21-alpine AS base
  WORKDIR /src
- COPY go.mod go.sum .
  RUN --mount=type=cache,target=/go/pkg/mod/ \
+     --mount=type=bind,source=go.sum,target=go.sum \
+     --mount=type=bind,source=go.mod,target=go.mod \
      go mod download -x
- COPY . .

  FROM base AS build-client
  RUN --mount=type=cache,target=/go/pkg/mod/ \
+     --mount=type=bind,target=. \
      go build -o /bin/client ./cmd/client

  FROM base AS build-server
  RUN --mount=type=cache,target=/go/pkg/mod/ \
+     --mount=type=bind,target=. \
      go build -o /bin/server ./cmd/server

  FROM scratch AS client
  COPY --from=build-client /bin/client /bin/
  ENTRYPOINT [ "/bin/client" ]

  FROM scratch AS server
  COPY --from=build-server /bin/server /bin/
  ENTRYPOINT [ "/bin/server" ]
```



## Reference

* https://docs.docker.com/engine/reference/builder/#run---mount