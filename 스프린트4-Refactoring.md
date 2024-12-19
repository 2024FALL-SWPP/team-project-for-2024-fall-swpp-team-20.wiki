# Sprint 4 - Refactoring

## 디자인 패턴 적용을 위한 코드 리팩토링

원래 코드에서 `PlayManager`가 담당하던 역할은 다음과 같습니다.
- BedInteration 관련 함수 (잠 자기, 깨우기)
- Stage 관련 함수(Init stage, succeed, fail 등)
- `ChangeLandscape()` : 바깥 풍경 설정
- `ToggleCanInteract()` : 플레이어의 입력을 받을지 여부 설정

SRP를 만족하기 위해서, `LandscapeManager`, `StageManager`, `BedInterationManager`로 각각의 기능을 나누었습니다.
이후 `PlayManager` 는 삭제하였습니다.

마찬가지로, 사물과 Interaction을 담당하는 코드가 Camera가 보고 있는 방향과 밀접한 관련이 있기 때문에, `CameraController`에서 관리하고 있었습니다. 하지만 이 방식도 SRP를 만족하지 않기 때문에 `CameraController`와 `InteractionHandler`의 두 코드로 분리하여 기능을 나누었습니다. ([PR #88](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/88))

## 코드 중복 방지

### 1. Anomaly에서 각각 불러왔던 `storage = map.GetComponent<ObjectStorage>();` 코드를 Anomaly.cs의 Anomaly 클래스로 옮김

스프린트 3에서, 코드 내에서 자주 찾아야 하는 오브젝트를 미리 찾아두는 스크립트인 `ObjectStorage`를 만들었습니다. 해당 스크립트의 경우 모든 Anomaly에서 불러와서 접근해야하는 만큼, 중복된 코드를 제거하기 위해서 ObjectStorage를 찾는 코드를 `Anomaly` 추상 클래스에 이동하였습니다. ([PR #185](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/185))

### 2. HardAnomaly.cs에서 `SetHardAnomalyCode()`

HardAnomaly에서는, 해당 이상현상을 설명하기 위해 `SetHardAnomalyCode()`라는 함수를 부르게 됩니다. 원래는 이 함수가 abstract로 선언되어 있고, 각 구현에서 해당 함수에 `GameManager.GetInstance().um.ShowCharacterScript(GetHardAnomalyCode());`로 동일하게 작성되어 있었습니다. 중복된 코드를 HardAnomaly의 함수로 이동했습니다. ([PR #185](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/185))

### 3. `ToggleInteraction()`과 `ToggleActionAvailability()`

BedInteractionManager.cs의 `ToggleInteraction()` 함수와 StageManager.cs의 `ToggleActionAvailability()` 함수가 정확히 동일한 동작을 하고 있었습니다. 따라서 두 함수를 `ToggleActionAvailability()` 함수만을 이용하는 것으로 통일하여 중복된 코드를 제거하였습니다.

## Interaction 로직 개선

원래 `InteractionHander.cs`에는 두 개의 변수가 있었습니다. `bool canInteract`는 플레이어가 인터랙션이 가능한 상태인지를 나타냅니다. 즉, 플레이어가 잠들고 있거나, 다른 행동을 하지 않고 있음을 의미합니다. `ImmInteractable`은 현재 당장 플레이어가 인터랙션이 가능한지를 나타냅니다. 화면의 RayCast가 인터랙터블한 오브젝트에 맞았음을 의미하는 것입니다. 이 둘의 차이 때문에, 코드를 읽거나 수정할 때 어려운 점이 많았기 때문에, 로직을 개선하고 코드를 간단하게 수정하였습니다. ([PR #185](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/185))


## GameManager.cs에서 `prevStage`를 삭제하고 StageManager에서 `currentStage`를 정적변수로 선언하여 관리

GameManager에서도 `prevStage`를 관리하고 있었는데, 코드의 깔끔함과, 독립성을 보장하기 위해 Stage관련 변수를 삭제하고 StageManager에서 관리하도록 하였습니다. StageManager에서도 이미 관리하던 `currentStage` 변수를 static으로 선언하여 게임흐름 전체적으로 관리할 수 있도록 수정되었습니다. ([PR #185](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-20/pull/185))

## 기타 사항
- InitializeStage에서 playerController를 중복해 불러오는 부분 삭제
- MapController.cs에서 ClearCurrentMap의 currentMap을 삭제하는 복잡한 로직 대신 단순히 null로 바꿔주도록 구현

이외에도 위와 같은 사소한 변경점들이 있습니다.
