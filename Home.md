## 2022-3사번 루키캠프
## **5조 좋아해조** 기술 위키

----

# 1. VCS(Version Control System)
기본적으로 Git(Github)을 이용하여 형상관리 합니다.
## 1-1. Commit Message
협업에 용이하도록, 커밋 메시지는 [커밋 메시지 컨벤션](https://www.conventionalcommits.org/en/v1.0.0/)을 따르려고 노력하나,  
현재는 type과 간단한 description만 작성하고 있습니다.  
추가 협의를 통하여 우리 프로젝트에 맞는 커밋 메시지 범위를 찾을 예정입니다.

## 1-2. Git Branch 전략
Git Branch 전략엔 대표적으로 `Git Flow`, `Github Flow`, `Gitlab Flow`가 있습니다.  
5조는 `Github Flow` 전략을 채택하였으며, 조금의 변형을 주어 우리에 맞게 사용하고 있습니다.  
그 중에서도 변하지 않는 것은 CI/CD(Github Action)을 통해, `master` 브랜치는 항상 바로 배포할 수 있도록 합니다.  
만약 기능을 추가/수정/삭제 해야한다면, **새로운 브랜치**를 만들고, `PR`을 이용해 간단히 리뷰하고, `master`에 Merge합니다.

> [Git Branch 전략 참고 블로그](https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/)

# 2. CI/CD (w/ Github Action)
5조는 CI/CD를 통하여 지속적으로 통합/배포하고 있습니다.  
Action의 이름은 `Docker`입니다.
- master 브랜치에 push/pr시에 빌드/배포
- 빌드와 도커 이미지 배포는 Github Action 인스턴스를 사용
- 조금 빠른 빌드를 위해 캐쉬를 사용 (Github Action:cache@v3, Cache docker layers)
- 파이프라인 구성: `build`, `deploy`
    * 빌드
    * 도커 이미지 배포
    * self-hosted server에 Spring boot instance 배포

## 2-1. CI/CD 프로세스 설명
### 1. job: build
#### 1-1. 실행 될 트리거 설정  
master 브랜치에 push/PR이 온다면, CI/CD 파이프라인 `Docker`를 실행합니다.

```yaml
on:
  push:
    branches: [ "master" ]
    # Publish semver tags as releases.
    tags: [ 'v*.*.*' ]
  pull_request:
    branches: [ "master" ]
```  


#### 1-2. env 설정 
환경 변수 설정을 이용해 편리하게 `yaml`파일을 작성합니다.
```yaml
    - REGISTRY: ghcr.io
    - IMAGE_NAME: ${{github.repository}}
```  


#### 1-3. build 스코프
어떤 환경에서 해당 명령이 실행될 것인지와 그에 수반한 환경을 설정합니다.
빌드/이미지 배포는 Github Action의 인스턴스(최신 리눅스)를 사용하여 빌드합니다.
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      # This is used to complete the identity challenge
      # with sigstore/fulcio when running outside of PRs.
      id-token: write
```

#### 1-4. 환경 변수 변경
가장 먼저 실행하는 명령어는 환경 변수를 수정하는 것입니다. (이유는 후술)
```yaml
steps:
      - name: PrepareReg Names
        run: |
          echo IMAGE_REPOSITORY=$(echo ${{ github.repository }} | tr '[:upper:]' '[:lower:]') >> $GITHUB_ENV
          echo IMAGE_TAG=$(echo ${{ github.ref }} | tr '[:upper:]' '[:lower:]' | awk '{split($0,a,"/"); print a[3]}') >> $GITHUB_ENV
```

> 현재 깃헙 레포지토리 경로는 `KYankee6/rookie-camp`입니다.  
> 아쉽게도 환경 변수를 그대로 사용한다면, Docker pull 명령어에 오류가 발생됩니다.  
> 원인은 [도커 레포지토리 이름 명명 규칙](https://docs.docker.com/docker-hub/repos/#:~:text=The%20repository%20name%20needs%20to%20be%20unique%20in%20that%20namespace%2C%20can%20be%20two%20to%20255%20characters%2C%20and%20can%20only%20contain%20lowercase%20letters%2C%20numbers%2C%20hyphens%20(%2D)%2C%20and%20underscores%20(_).) 때문입니다.  
> 이를 해결하기 위해, 이름을 모두 소문자로 바꿔주는 작업입니다.  
>(이 또한 도커 이미지 이름을 "ghcr.io/kyankee6/rookie-camp"로 하여 헷갈림이 적게 하기 위함입니다.")

#### 1-5. 체크아웃 레포지토리, 캐쉬 레이어
현재 레포지토리("github.com/KYankee6/rookie-camp.git")를 체크아웃하고, 캐쉬에 저장합니다.
```yaml
 - name: Checkout repository
        uses: actions/checkout@v3
 - name: Cache docker layers
        uses: actions/cache@v3
```
> 현재 캐쉬 태그를 저장하고 있지만 빌드 속도에 큰 차이는 못느끼고 있습니다.  
> 다만 이 액션에 소모되는 시간이 5분가량이기에 더 빠르게 빌드하고 싶지만, 먼저 프로젝트 완성에 조금 더 초첨을 두는 중입니다.

#### 1-6. cosign 설치
`cosign`은 늘어나는 도커 이미지와 혹여 취약한 환경에 대비한 툴입니다.  
태그에 사인하고, 이를 이용하기 위하여 유저에게 `비밀번호`를 입력하도록 합니다.
```yaml
  - name: Install cosign
        if: github.event_name != 'pull_request'
        uses: sigstore/cosign-installer@7e0881f8fe90b25e305bbf0309761e9314607e25
        with:
          cosign-release: 'v1.9.0'
```
> 저희 조는 CI/CD나 DevOps에 대한 경험이 전무하여 `cosign`툴 사용 중 일어나는 에러를 처리하지 못하고 있습니다.   
> 일단 모든 이미지에 사인은하고, 올리고 있으나 사용하진 않습니다.

#### 1-7. buildx 설치
`buildx`는 여러 플랫폼(ex _linux/amd64, linux/arm64, linux/ppc64le, linux/s390x_)에서 사용 가능한 빌드 툴입니다.  
이를 이용하여 도커 이미지를 빌드, 푸시할 수 있습니다.
```yaml
    - name: Setup Docker buildx
        uses: docker/setup-buildx-action@79abd3f86f79a9d68a23c75a09a9a85889262adf
```
#### 1-8. Docker Registry 로그인
`Docker Registry`에 로그인하여 도커 이미지 push할 준비합니다.  
위에 설명했읏이 레지스트리는 `ghcr.io`에 push합니다.

```yaml
 # Login against a Docker registry except on PR
      # https://github.com/docker/login-action
      - name: Log into registry ${{ env.REGISTRY }}
        if: github.event_name != 'pull_request'
        uses: docker/login-action@28218f9b04b4f3f62068d7b6ce6ca5b26e35336c
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

#### 1-9. Docker metadata 추출
도커 이미지 태그에 필요한 태그, 라벨 등을 추출합니다.  
추후 푸쉬에 `빌더`, `라벨`에 사용됩니다.

```yaml
 # Extract metadata (tags, labels) for Docker
      # https://github.com/docker/metadata-action
      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
```

#### 1-10. Docker 이미지 빌드, 푸쉬
도커 이미지를 빌드하고, 푸쉬합니다.
```yaml
# Build and push Docker image with Buildx (don't push on PR)
      # https://github.com/docker/build-push-action
      - name: Build and push Docker image
        id: build-and-push
        uses: docker/build-push-action@ac9327eae2b366085ac7f6a2d02df8aa8ead720a
        with:
          context: .
          builder: ${{ steps.buildx.outputs.name }}
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{env.REGISTRY}}/${{ env.IMAGE_REPOSITORY }}:${{ env.IMAGE_TAG }}
          labels: ${{ steps.meta.outputs.labels }}
```

도커 이미지 빌드에 사용되는 설정은 `Dockerfile`에 존재합니다.
1. maven builder를 설정하고, 도커 컨테이너에 소스와 maven 빌드 설정 파일을 옮깁니다.
2. mvn package 명령을 통해 빌드하고 `.war`파일을 옮깁니다.
3. 빌드 인자로 `port`를 받습니다. 이를 `expose`시켜 컨테이너 외부 접속을 가능하도록 합니다.
4. 지역 설정이후 `Entrypoint`를 통해 실행시킵니다.

```Dockerfile
#FROM shclub/build-tool:v1.0.0 as MAVEN_BUILD
FROM  maven:3.8.4-openjdk-17 AS MAVEN_BUILD

RUN mkdir -p build
WORKDIR /build

COPY pom.xml ./
COPY src ./src

COPY . ./
RUN mvn package

ARG port
EXPOSE ${port}

FROM eclipse-temurin:17.0.2_8-jre-alpine
COPY --from=MAVEN_BUILD  /build/target/*.war app.war


ENV TZ Asia/Seoul
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

ENV SPRING_PROFILES_ACTIVE dev

ENV JAVA_OPTS="-XX:+UnlockExperimentalVMOptions -XX:+UseCGroupMemoryLimitForHeap -XX:MaxRAMFraction=1 -XshowSettings:vm"
ENV JAVA_OPTS="${JAVA_OPTS} -XX:+UseG1GC -XX:+UnlockDiagnosticVMOptions -XX:+G1SummarizeConcMark -XX:InitiatingHeapOccupancyPercent=35 -XX:G1ConcRefinementThreads=20"

#ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar  app.jar "]

#ENTRYPOINT ["sh", "-c", "java -jar  app.jar "]

ENTRYPOINT ["java", "-jar","app.war"]
```

이로써 `build` job이 끝납니다.

### 2. job: deploy  
#### 2-1. 배포 환경 설정  
   배포 환경은 `self-hosted` 환경에서 진행됩니다.  
   이를 위해 배정받은 KT instance를 github 설정하였습니다.  
   또한, `tmux`를 이용하여 Github Action 리스너를 만들어 두었습니다.
```yaml
 needs: build
    name: Deploy
    runs-on: self-hosted
```

#### 2-2. 환경 변수 설정(상동)  
#### 2-3. Docker Registry 로그인(상동)  
#### 2-4. selft-hosted 서버에 spring-boot instance 배포  
먼저 현재 도커에서 `spring` 인 컨테이너/이미지를 모두 멈추고 삭제합니다.  
이후 `build`단계에서 배포된 이미지를 받아옵니다.  
이후 `springboot-instance` 이름으로 백그라운드 실행합니다.  
외부에 열린 포트는 github 설정에 비밀로 담아두었고, 내부의 스프링 부트 포트인 8081로 연결됩니다.

```yaml
     - name: Docker deploy self- hosted server
        run: |
           docker ps -qa --filter "name=spring" | xargs -r docker stop | xargs -r docker rm 
           docker pull ${{env.REGISTRY}}/${{ env.IMAGE_REPOSITORY }}:${{ env.IMAGE_TAG }}
           docker run -d -p ${{secrets.PORT}}:8081 --name springboot-instance --restart always ${{env.REGISTRY}}/${{ env.IMAGE_REPOSITORY }}:${{ env.IMAGE_TAG }}
```     

이로써 빌드 작업도 마무리 되었습니다.  
CI/CD를 통하여 반복적이고 시간소모적인 빌드/배포시간을 아껴 생산성을 높일 수 있습니다.

# 3. FE 개발 과정
FE 개발 과정에서 변경된 사항을 기록합니다.

## 3-1. 변경사항
### 1. 업종별 페이지 개선
#### 1-1. 해시태그 삭제
업종별 페이지에서 상품 밑에 있던 해시태그를 없애고 설명을 붙임으로써 뎁스를 줄이고, 상품들을 한눈에 확인할 수 있도록 합니다.
#### 1-2. 서비스별 페이지 삭제
기존에 서비스별 페이지와 업종별 페이지가 있었으나, 서비스별 페이지를 삭제하고 서비스별 태그를 업종별 페이지에 추가함으로써 상품 이동 경로를 줄이고 탐색을 용이하게 합니다.
![image](https://user-images.githubusercontent.com/77955993/192981883-80f31084-a9fe-4f88-89c2-d7501a07f2d3.png)
#### 1-3.제품을 6개씩 로드
기존에 모든 상품이 한줄에 3개씩 로드되었으나, 이를 한줄에 3개씩 두줄로 총 6개만 나타나도록 수정하고 더보기 버튼을 통해 다음 제품들을 확일 할 수 있습니다.

![image](https://user-images.githubusercontent.com/48480825/193972206-f337c88f-4756-4db9-8566-5c68f8dda8ad.png)


# 4. BE 개발 과정
BE 개발 과정을 정리합니다.

## 4-1. Database ERD
<img src="https://user-images.githubusercontent.com/48480825/193956622-c6ee2533-d92d-4676-b35a-d2136455e4b8.png" width="600" height="600">


## 4-2. API
#### 4-1 product 정보 리스트화
```
/api/v1/product
```
#### 4-2 hashtag 리스트화
```
/api/v1/hashtag
```
<img src="https://user-images.githubusercontent.com/48480825/193970923-ab6e3b34-52a8-4943-8e96-1b5dcffbc27a.png" width="300" height="300">


#### 4-4 hashtaglist category만 리스트화
```
/api/v1/index?servId=1&entSize=1
```
<img src="https://user-images.githubusercontent.com/48480825/193969698-025f456e-7a17-4b27-994d-c3bf897a7424.png" width="900" height="300">
