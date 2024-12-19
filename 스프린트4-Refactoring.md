# Sprint 4 - Refactoring

### 1. Anomaly에서 각각 불러왔던 `storage = map.GetComponent<ObjectStorage>();` 코드를 Anomaly.cs의 Anomaly 클래스로 옮겨 중복 방지

    스프린트 3에서, 코드 내에서 자주 찾아야 하는 오브젝트를 미리 찾아두는 스크립트인 `ObjectStorage`를 만들었습니다. 해당 스크립트의 경우 모든 Anomaly에서 불러와서 접근해야하는 만큼, 중복된 코드를 제거하기 위해서 ObjectStorage를 찾는 코드를 `Anomaly` 추상 클래스에 이동하였습니다.

2. HardAnomaly.cs에서 SetHardAnomalyCode가 하는 일이 결국 GameManager.GetInstance().um.ShowCharacterScript(GetHardAnomalyCode());와 동일함. 따라서 override function이 아닌 하나의 void 함수로 작성

3. InteractionHandler.cs에서 CanInteract와 ImmInteractable logic 개선

4. BedInteractionManager.cs의 ToggleInteraction 함수와 StageManager.cs의 ToggleActionAvailability 함수가 정확히 동일한 동작을 함. 따라서 ToggleActionAvailability로 통일

5. GameManager.cs에서 prevStage를 삭제하고 StageManager에서 currentStage를 정적변수로 선언하여 관리

6. InitializeStage에서 playerController를 중복해 불러오는 부분 삭제

7. MapController.cs에서 ClearCurrentMap의 currentMap을 삭제하는 복잡한 로직 대신 단순히 null로 바꿔주도록 구현
