* Dokcer Compose Watch는 2.22 버전 이후로 사용 가능
* 손쉽게 development workflow를 구축할 수 있음
  * 소스 코드를 변경하면 서비스가 자동으로 업데이트 되는 것과 같은 것
* watch mode는 volume mount 기능을 대체하지는 못하지만, 특별하게 컨테이너 안에서 개발하는 것에 적합하여 존재하는 기능임

## Prerequisites

서비스 이미지에 다음 바이너리를 포함하고 있어야지 `watch` 를 사용할 수 있음

* `stat`
* `mkdir`
* `rmdir`
* `tar`

`watch`는 컨테이너의 `USER`가 target path를 업데이트할 수 있는 권한이 필요하기 때문에 Dockerfile에서 `COPY` 인스트럭션을 사용한다면 `COPY --chown`을 사용해서 설정된 유저에게 파일에 대한 권한을 주어야 함

```sh
# Run as a non-privileged user
RUN adduser -ms /bin/bash -u 1001 app
USER app

# Copy source files into application directory
COPY --chown=app:app . /app
```



## action

* `sync` : 호스트에서 파일 변경을 서비스 컨테이너에도 반영하기 때문에, Hot Reload를 지원하는 프레임워크에 사용하기에 적합함
* `rebuild` : 호스트에서 파일 변경하면 이미지를 다시 빌드하기 때문에, 컴파일되는 언어에 적합함 (e.g. `package.json`)
* `sync+restart` : 호스트에의 파일 변경을 서비스 컨테이너에 반영하고 재시작하기 때문에, 이미지를 다시 빌드하지 않고 메인 프로세스만 다시 시작하면 될 때 유용함 (e.g. `nginx.conf`, `.env`)



## Path and Target

* `path` 필드는 `action`을 적용할 호스트의 경로를 설정하는 것
* `target` 필드는 컨테이너에 어떤 경로를 맵핑할지 설정하는 것

```yaml
services:
  web:
    build: .
    command: npm start
    develop:
      watch:
        - action: sync
          path: ./web
          target: /src/web
          ignore:
            - node_modules/
        - action: rebuild
          path: package.json
```



## Reference

* https://docs.docker.com/compose/file-watch/

