# Sprint 4 - Testing

이 문서는 프로젝트 Don't Sleep에서 진행한 테스팅에 대해서 설명하고 있습니다.

## Unity Test Framework

Unity는 기본적으로 프로젝트 테스트를 위해 Unity Test Framework를 지원하고 있습니다. 해당 프레임워크를 사용하면 게임 플레이와 관련된 테스트를 **PlayMode**에서, 에디터와 관련된 내용을 **EditTest**에서 진행할 수 있습니다. 저희 프로젝트에서는 게임 플레이와 관련된 테스트를 위해 PlayMode Test기능을 활용하고 있습니다.

게임의 전체적인 기능을 담당하는 코드를 포함하는 Assembly Definition 파일을 프로젝트의 `/Assets/` 디렉토리에 생성하고, `/TestPlayMode/` 디렉토리에 테스트 관련 Assembly Definition 파일을 새로 생성해주었습니다. 이렇게 설정하여 게임 파일에는 테스트 코드가 포함되지 않고, 테스트 파일은 게임 어셈블리를 참조하여 게임의 전체적인 기능에 대한 테스트를 진행할 수 있습니다.

## 테스트 진행 사항

프로젝트를 진행하면서 각 오브젝트에서 `FindObjectByType()`, `GetComponent<>()` 등의 함수를 통해서 다른 오브젝트를 참조해서 사용하는 일이 많았습니다. 특히 `GameManager`는 `PlayerController`, `StageManager`, `UIManager` 등 게임에서 중요한 역할을 담당하는 오브젝트를 참조하고 있습니다. 따라서 해당 오브젝트를 제대로 참조하지 못하고 `null` 값을 참조하고 있는 경우, 게임의 플레이에 큰 영향을 끼칠 수 있고, 게임을 실행하고 있는 도중 크래시가 나는 등의 오류가 생길 수 있습니다. 따라서 `GameManager`가 게임 시작 이후 이런 오브젝트를 잘 레퍼런스 하고 있는지가 중요한 테스트 요소 중 하나였고, 매번 눈으로 확인하기는 어려웠기 때문에 Unity Test Framework를 이용하여 다음과 같은 테스트를 작성하였습니다.

``` cs
[UnityTest]
public IEnumerator ManagersAreLoadedInGameScene()
{
    yield return SceneManager.LoadSceneAsync("GameScene");

    GameManager gameManager = GameObject.FindObjectOfType<GameManager>();

    Assert.IsNotNull(gameManager, "GameManager가 로드되지 않았습니다.");
    Assert.IsNotNull(gameManager.player, "player를 레퍼런스하고 있지 않습니다.");
    Assert.IsNotNull(gameManager.stageManager, "StageManager를 레퍼런스하고 있지 않습니다.");
    Assert.IsNotNull(gameManager.bedInteractionManager, "BedInteractionManager를 레퍼런스하고 있지 않습니다.");
    Assert.IsNotNull(gameManager.um, "UIManager를 레퍼런스하고 있지 않습니다.");
    Assert.IsNotNull(gameManager.sm, "SoundManager를 레퍼런스하고 있지 않습니다.");
}
```

이렇게 테스트를 작성하면 Unity Editor의 Test Runner 창에서 테스트 진행 버튼을 누를 때 마다 손쉽게 테스트를 진행할 수 있었습니다.

이외에도 게임 시작 버튼을 눌렀을 때 원하는 씬이 잘 로드되고 로드된 씬에서 `GameManager`가 적절한 오브젝트를 잘 레퍼런스 하고 있는지, 이상현상 구현을 위해 `ObjectStorage` 클래스에 저장한 오브젝트는 Dangling Pointer가 되지 않는 지 등에 대한 테스트를 자동화하였습니다.

## Unity GameCI

이 과정은 모든 개발자가 커밋 전에 Unity Editor에서 테스트를 눌러보거나, PM이 모든 PR을 리뷰할 때 마다 수동 테스트와 더불어 자동 테스트도 진행해야하는 번거로움이 있습니다. 따라서 프로젝트의 Github 레포지토리에 Github Action인 [Unity GameCI](https://game.ci/)를 추가하여 이 과정을 더 편리하게 진행할 수 있도록 설정하였습니다.

위 테스트를 사용하면, 각 PR 마다 Github의 가상 환경에서 Unity 프로젝트가 잘 빌드 되는지, 작성한 테스트가 잘 통과 되는지 확인할 수 있기 때문에 모든 프로젝트 팀원들의 컴퓨터에서 충돌없이 잘 빌드될 수 있도록 프로젝트를 유지할 수 있습니다. 따라서 프로젝트에 `unity-build.yml`([링크](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/blob/develop/.github/workflows/unity-build.yml))를 작성하여 Github Action이 자동으로 Unity Test를 수행할 수 있도록 하였습니다.

현재 프로젝트의 `feat/137-add-test-files` 브랜치에 테스트 파일이 작성되어 있으나, 해당 테스트가 Github의 가상 환경에서는 정상적으로 통과되지 않습니다. 프로젝트의 Map에 `.blend` 파일을 인식하지 못하는 문제가 있는 것으로 확인했습니다. 따라서 해당 파일을 `.fbx` 파일로 변환한 후에 자동화 테스트 branch를 `develop` 에 merge할 예정입니다. 현재는 프로젝트가 정상적으로 빌드되는지 여부만 자동으로 확인하고 있습니다.

![image](https://github.com/user-attachments/assets/2bbcbd79-6cf3-4074-af87-f134972d87f0)

프로젝트가 정상적으로 빌드될 수 있도록 수정한 뒤에 GameCI에서 Unity Test Framework를 통해 진행된 테스트들을 확인한 결과, 모두 잘 진행되어야만 Github Action을 통과하는 것을 확인할 수 있었습니다. 다음 그림과 같이 작성한 테스트를 실행하고 테스트가 잘 통과하는지 여부를 자동으로 체크해주는 모습을 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/c769162a-8869-4147-b86a-22b8f20ebef7)

스프린트 4에서 Github Action을 하나 더 추가하여 Deployment 또한 자동화 했습니다. GameCI를 이용해서 빌드 테스트 이후에, 해당 빌드를 Github Pages를 활용하여 배포할 수 있도록 하는 스크립트를 작성하였기 때문에, `main` 브랜치에 머지된 게임 코드는 해당 자동화 스크립트를 통해 WebGL로 빌드되고, Github Pages를 통해 배포되어 [여기](https://2024fall-swpp.github.io/team-project-for-2024-fall-swpp-team-20/)에서 게임을 실행해볼 수 있습니다.

## 수동 테스트

게임 개발의 경우 자동화 할 수 있는 테스트는 굉장히 제한적입니다. 게임을 플레이해보아야만 확인할 수 있는 테스트에 대해서는 수동으로 테스트를 진행하였습니다. PM은 각 PR을 리뷰하기 전에 로컬에 해당 branch를 Pull하고, Unity Editor에서 게임을 플레이하면서 원하는 기능이 잘 구현되었는지 확인한 뒤에 코드 리뷰를 진행하였습니다.

수동 테스트에서 피드백을 통해 수정된 PR은 다음에 있습니다.


프로젝트의 모든 PR은 merge하기 전에 PM이 Unity Editor에서 수동으로 기능에 대한 테스트를 진행합니다.
테스트 결과 문제가 있어 피드백한 PR들은 여기에 정리되어 있습니다.

| PR # | 테스트 피드백 링크 |
|--|--|
|PR [#88](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/88): 코드 리팩토링 | [Slack Link](https://2024fallswppimo.slack.com/archives/C07JD065SKF/p1731663971726789) |
|PR [#127](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/127): 맵 에셋 수정 | [Slack Link](https://2024fallswppimo.slack.com/archives/C07Q8K69QQP/p1732506661298019) |
|PR [#144](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/144): 사람 애니메이션 수정 | [Slack Link](https://2024fallswppimo.slack.com/archives/C07JD065SKF/p1732768894713689) |
