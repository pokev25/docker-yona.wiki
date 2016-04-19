`config.sh` 파일을 열어서 필요한 정보를 수정합니다.

만약 기존의 yona를 사용하고 있다면 `YONA_HOME`의 경로를 기존의 프로젝트 경로로 지정합니다.
YONA_HOME의 `conf/`, `repo/`, `uploads/` 를 자동으로 읽어 사용하게 됩니다.
새롭게 시작한다면 YONA_HOME에 지정한 디렉토리 안에 이 디렉토리와 파일들이 생성됩니다.

```
vi config.sh
```
```bash
#!/bin/bash

############################################################
## docker project name
PROJECT_NAME="docker-yona"
############################################################
## docker configurations
DOCKER_USER="pokev25"
DOCKER_VERSION="1.0.2"
DOCKER_NAME="yona"
DOCKER_IMAGE="$DOCKER_USER/$DOCKER_NAME:$DOCKER_VERSION"
############################################################
## container configurations
DOCKER_CONTAINER_NAME="yona"
DOCKER_CONTAINER_PORT="9000"
############################################################
#YONA_HOME="/home/yona"
YONA_OPT="-Xmx2048m -Xms1024m"
############################################################
```

