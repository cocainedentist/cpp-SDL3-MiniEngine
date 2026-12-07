# Cpp SDL3 Mini Engine
 
언리얼 엔진 구조를 따라 C++로 만든 작은 2D 게임 엔진입니다.
콘솔에서 돌아가던 [Cpp-ConsoleEngine](https://github.com/cocainedentist/cppPractice)을 컴포넌트 구조로 바꾸고, SDL3로 창을 띄워 그래픽으로 렌더링하도록 확장했습니다.
 
<!-- 실행 화면 스크린샷을 여기에 넣기 -->
 
## 실행 화면
 
`Level01.map`을 읽어 30×30 픽셀 타일로 그립니다.
 
```
**********
*P       *
*        *
*        *
*        *
*        *
*    M   *
*        *
*       G*
**********
```
 
| 기호 | 액터 | 색 |
| --- | --- | --- |
| `*` | 벽 | 회색 |
| `P` | 플레이어 | 빨강 |
| `M` | 몬스터 | 파랑 |
| `G` | 골 | 노랑 |
 
방향키나 WASD로 이동하고, ESC로 종료합니다. 몬스터는 일정 시간마다 랜덤한 방향으로 움직입니다.
 
## 콘솔 버전에서 바뀐 점
 
| | Cpp-ConsoleEngine | 이 프로젝트 |
| --- | --- | --- |
| 출력 | 콘솔 문자 | SDL3 창, 사각형 렌더링 |
| 입력 | `_getch()` (입력이 올 때까지 멈춤) | SDL 이벤트 (게임 루프가 계속 돎) |
| 액터 기능 | AActor에 모양, 충돌이 직접 들어 있음 | 컴포넌트로 분리 |
| 시간 | 없음 | `UTimer`로 프레임마다 DeltaSeconds 계산 |
| 게임 규칙 | 없음 | `AGameMode`에서 몬스터 충돌, 골 도착 검사 |
 
## 구조
 
```
FEngine (싱글톤, GEngine)
 ├── UTimer          # DeltaSeconds
 ├── UInput          # SDL 키 입력
 └── UWorld
      └── AActor
           └── UComponent
                ├── USceneComponent
                │    ├── UPaperFlipbookComponent   # 그리기 (모양, 색, ZOrder)
                │    └── UCollisionComponent        # 충돌 (Block / Overlap)
                └── UActorComponent
```
 
### 컴포넌트 시스템
- 액터는 컴포넌트 목록만 가지고, 그리기와 충돌은 컴포넌트가 맡음
- `UWorld::Render`는 모든 액터의 컴포넌트 중 `USceneComponent`인 것만 골라서 `Render` 호출
- `UComponent`는 순수 가상 함수 `Tick`을 가진 추상 클래스
- 액터 소멸자에서 가지고 있는 컴포넌트를 함께 해제
 
### 렌더링
- SDL3로 800×600 창과 렌더러 생성
- 매 프레임 화면을 지우고, 액터마다 위치 × 30픽셀 크기의 사각형을 그림
- ZOrder 기준으로 액터를 정렬해 바닥 → 벽 → 몬스터 → 플레이어 순으로 그림
 
### 충돌
- `UCollisionComponent`에 `bIsCollision`(충돌 여부), `bIsOverlap`(통과 여부)을 두어 벽처럼 막는 것과 겹쳐도 되는 것을 구분
- 이동 후 다른 액터와 충돌하면 원래 위치로 되돌림
 
### 시간
- `SDL_GetTicksNS()`로 나노초 단위 시간을 받아 프레임 간 DeltaSeconds 계산
- 몬스터는 DeltaSeconds를 누적해서 일정 시간이 지났을 때만 이동
 
## 개발 환경
 
| 항목 | 내용 |
| --- | --- |
| 언어 | C++ |
| 라이브러리 | SDL3 |
| IDE | Visual Studio 2022 |
| 플랫폼 | Windows |
 
## 실행 방법
 
1. `L20251020_Engine.sln`을 Visual Studio로 열기
2. 플랫폼을 **x64**로 선택하고 `Ctrl + F5`
   - SDL3 헤더와 라이브러리는 `SDL3` 폴더에 들어 있고, 빌드 후 `SDL3.dll`이 실행 폴더로 자동 복사됩니다.
3. `Level01.map`이 실행 위치(프로젝트 폴더)에 있는지 확인
 
