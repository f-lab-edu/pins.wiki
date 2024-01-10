# 문제 정의

최근 프로젝트 업데이트 과정에서 Xcode 15의 새로운 기능들이 도입되었습니다. 

이에 따라 에셋 카탈로그와 시뮬레이션 아카이브 등 Xcode 15부터 지원되는 기능들이 프로젝트에 포함되었지만, 기존의 GitHub Actions 워크플로우는 Xcode 14 버전으로 설정되어 있었습니다. 

이로 인해 빌드 프로세스가 제대로 수행되지 않는 문제가 발생했습니다.

![image](https://github.com/f-lab-edu/pins/assets/16567811/80744e75-8d80-4a0b-ba08-85e0476aacfd)

# 기존 워크플로우 문제 진단

기존 워크플로우는 다음과 같이 `macos-latest`로 설정되어 있었습니다.

```
// cd.yml
...
jobs:
  deploy:
    runs-on: macos-latest
...
```

처음에는 macos-latest 설정이 최신 macOS 버전을 자동으로 선택해 줄 것으로 예상했습니다. 

하지만 [GitHub Actions 공식 블로그](https://github.blog/changelog/2022-10-03-github-actions-jobs-running-on-macos-latest-are-now-running-on-macos-12/)의 내용에 따르면 macos-latest는 macOS 12 버전을 의미하며 이는 Xcode 15를 지원하지 않았습니다. 

이를 확인하기 위해 [runner-images 문서](https://github.com/actions/runner-images/blob/main/images/macos/macos-12-Readme.md)를 참조했고 macOS 12에서 지원되는 최고 버전이 Xcode 14.2임을 알게 되었습니다.

# 해결 방법

해결책으로는 Xcode 15를 포함하는 macOS 13 버전으로 워크플로우를 업데이트하는 것이었습니다. 

다행히 [macos 13에 대한 지원이 최근 시작](https://github.com/actions/runner-images/blob/main/images/macos/macos-13-Readme.md)되었고, 이를 통해 워크플로우를 다음과 같이 수정하여 문제를 해결할 수 있었습니다.

```
// cd.yml
...
jobs:
  deploy:
    runs-on: macos-13
    ...
    steps:
      - name: Checkout project
        uses: actions/checkout@v3
      - name: Setup Xcode version
        uses: maxim-lobanov/setup-xcode@v1
        with:
          xcode-version: '15.0'
...
```

이러한 문제 해결 과정은 GitHub Actions의 워크플로우 관리에 있어 중요한 교훈을 얻게 되었습니다. 

특히, macos-latest와 같은 태그는 항상 최신 버전을 의미하지 않을 수 있으며, 명확한 버전 관리를 위해서는 문서를 참조하여 정확한 버전을 지정하는 것이 중요하다는 점을 알게되었습니다.