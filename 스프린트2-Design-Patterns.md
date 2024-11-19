# Sprint 2 - 디자인 패턴

스프린트 2 후반부(11/13-11/19)에는 기존 코드 개발과 더불어서 수업시간에 배운 디자인 패턴을 적용하기 위해 코드를 리팩토링 하는 과정을 거쳤습니다. 이 문서는 이 작업으로 적용된 디자인 패턴에 대해서 설명하고 있습니다.

## SOLID Principles
코드를 리팩토링 하는 과정에서 가장 우선적으로 고려한 것은 SOLID 원칙에 맞도록 설계하는 것이었습니다. 이 과정에서 다음과 같은 코드 설계 및 수정이 있었습니다.

### Single Responsiblity Principle

  원래 코드에서 `PlayManager`가 담당하던 역할은 다음과 같습니다.
- BedInteration 관련 함수 (잠 자기, 깨우기)
- Stage 관련 함수(Init stage, succeed, fail 등)
- `ChangeLandscape()` : 바깥 풍경 설정
- `ToggleCanInteract()` : 플레이어의 입력을 받을지 여부 설정

SRP를 만족하기 위해서, `LandscapeManager`, `StageManager`, `BedInterationManager`로 각각의 기능을 나누었습니다.
이후 `PlayManager` 는 삭제하였습니다.

마찬가지로, 사물과 Interaction을 담당하는 코드가 Camera가 보고 있는 방향과 밀접한 관련이 있기 때문에, `CameraController`에서 관리하고 있었습니다. 하지만 이 방식도 SRP를 만족하지 않기 때문에 `CameraController`와 `InteractionHandler`의 두 코드로 분리하여 기능을 나누었습니다.

리팩토링 결과 클래스 다이어그램은 이렇게 그려집니다.

![PlayManager](https://github.com/user-attachments/assets/b00e6e87-5174-42d2-ad37-7b176d4da70b)
![CameraController](https://github.com/user-attachments/assets/614e147c-966b-4342-b045-8b54b86ef004)

### Open-Closed Principle

게임 내 이상현상(Anomaly)은 Open-Closed Principle을 준수하도록 설계되었습니다.
우선, `Anomaly`라는 부모 클래스를 정의하고, 각 이상현상 클래스는 이를 상속받아 Map에 이상현상을 적용하는 `Apply()` 메서드를 override하도록 구현하였습니다.

이러한 구조는 새로운 이상현상을 추가할 때 기존 코드를 수정하지 않고도 새로운 클래스만 추가함으로써 기능 확장이 가능하도록 설계된 것입니다.
특히, 복잡한 이상현상 구현이 필요한 경우에도 `Apply()` 외의 추가 메서드를 활용해 구현을 간소화할 수 있도록 확장성을 고려하였습니다.

### Liskov Substitution Principle

이상현상을 구현할 때, 어려운 이상현상들은 파훼하는 방법을 사용자에게 알려주어야 했습니다. 그래서 이 경우에 어려운 이상현상들을 랩탑에서 설명하기 위한 `SetHardAnomalyCodeForLaptop()`함수가 필요하였고, 따라서 이를 Anomaly 추상 클래스에 선언하려고 하였습니다. 하지만 쉬운 이상현상들은 이 함수를 구현하거나 호출할 일이 없기 때문에, LSP를 지키기 위해 Anomaly를 상속받는 HardAnomaly 추상 클래스를 만들어 이를 보완하였습니다.

``` c#
public abstract class Anomaly
{
    public abstract void Apply(GameObject map);
}

public abstract class HardAnomaly : Anomaly
{
    public Laptop laptop;
    public abstract void SetHardAnomalyCodeForLaptop();
}
```

### Interface Segregation Principle
### Dependency Inversion Principle

Dependency Inversion Principle을 만족하기 위해서, 맵에 Interatable한 오브젝트를 만들 때 `IInteractable` 인터페이스를 상속받도록 했습니다.

``` c#
public interface IInteractable
{
    void Interact(GameObject obj);
}
```

이후 플레이어가 해당 오브젝트와 상호작용 하려고 할 때, RayTracing으로 오브젝트를 가져온 다음, IInteractable의 `Interact()` 함수를 호출하도록 하여 DIP를 지키도록 하였습니다.

```c#
public void OnObjectInteraction(InputAction.CallbackContext value) {
        if (GameManager.GetInstance().GetState() != GameState.Playing) return;
        if (immInteractable) {
            GameObject target = hit.transform.gameObject;
            target.GetComponent<IInteractable>().Interact(target);
        }
    }
```

## Singleton Pattern
게임의 진행상황을 총괄적으로 관리하는 GameManager 오브젝트의 경우, 게임 시작 화면에서부터 게임 플레이화면에 이르기까지 하나의 객체로 해결하기를 원했습니다. 따라서 GameManager 오브젝트에 Singleton Pattern을 적용하였습니다.

``` c#
public class GameManager
{
    private volatile static GameManager instance;
	...

	public static GameManager GetInstance() {
        if (instance == null) {
            instance = new GameManager();
            instance.Initialize();
        }
        return instance;
    }
	...
}
```

위와 같이 작성되었기 때문에 다른 오브젝트에서 GameManager에 접근해야 하는 일이 생길 때, GameManager.GetInstance()로 접근할 수 있습니다.
