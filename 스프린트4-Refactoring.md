# Sprint 4 - Refactoring

1. Anomaly에서 각각 불러왔던 storage = map.GetComponent<ObjectStorage>(); 코드를 Anomaly.cs의 Anomaly 클래스로 옮겨 중복 방지
2. HardAnomaly.cs에서 SetHardAnomalyCode가 하는 일이 결국 GameManager.GetInstance().um.ShowCharacterScript(GetHardAnomalyCode());와 동일함. 따라서 override function이 아닌 하나의 void 함수로 작성
3. InteractionHandler.cs에서 CanInteract와 ImmInteractable logic 개선
4. BedInteractionManager.cs의 ToggleInteraction 함수와 StageManager.cs의 ToggleActionAvailability 함수가 정확히 동일한 동작을 함. 따라서 ToggleActionAvailability로 통일
5. GameManager.cs에서 prevStage를 삭제하고 StageManager에서 currentStage를 정적변수로 선언하여 관리
6. InitializeStage에서 playerController를 중복해 불러오는 부분 삭제
7. MapController.cs에서 ClearCurrentMap의 currentMap을 삭제하는 복잡한 로직 대신 단순히 null로 바꿔주도록 구현
