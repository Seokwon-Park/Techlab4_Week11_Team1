# Techlab4_Week11_Team1 — 애니메이션 시스템과 언리얼식 에디터 구조

> 크래프톤 정글 게임테크랩 4기 · 11주차 (2026-11-05 ~ 2026-11-12) · 1팀
> 10주차 엔진의 커밋 이력을 이어받았습니다.

## 개요

스켈레탈 메시 위에 애니메이션 시퀀스, 노티파이, 애니메이션 블루프린트(상태 기계), 루트 모션을 올렸습니다.
나는 애니메이션 시퀀스 뷰어와 스키닝 성능 비교 도구를 만들었고, 에디터 코드를 언리얼 엔진의 클래스 배치에 맞춰 다시 정리했습니다.

## 팀

`SeokwonPark`(박석원), `이승언`, `권혜원`, `Yoon`

## 주요 기능

- Anim Sequence 뷰어, 노티파이·노티파이 스테이트 편집과 저장
- AnimBlueprint 에디터: AnimGraph, 상태 기계, OnEnter/OnExit 이벤트
- 루트 모션과 에디터 미리보기, 블렌드 스페이스 에디터
- `ACharacter` 점프, 애니메이션 Lua 바인딩
- `.hproject` 기반 프로젝트 폴더 분리

## 내가 맡은 부분

- **애니메이션**: Anim Sequence 뷰어 프로토타입과 개선, 본 가중치(Heat) 시각화
- **성능 도구**: GPU 타이머, CPU·GPU 스키닝 비교 오버레이, 스키닝 방식 전환 명령어
- **공용 규약**: 팀 공용 규약 정의, `FTransform` 회전 표현 변경(`FRotator` → `FTransform`)
- **프로젝트 구조**: `.hproject`로 엔진과 프로젝트 폴더 분리
- **에디터 리팩터링**: 뷰포트 렌더를 뷰포트 클라이언트의 `Draw`로 이동, SIE를 레벨 에디터 뷰포트가 그리도록 변경, `UEditorEngine`의 `friend` 제거, 패널 일괄 통합, 에디터 Tick 단계 통합
- **수정**: SIE 피킹·기즈모 어긋남, 한글 경로에서 엔진이 종료되던 문제, 타이틀 바와 아이콘

## 구조

```mermaid
flowchart LR
    Seq[UAnimSequence] --> Notify["AnimNotify / NotifyState"]
    Seq --> ABP["AnimBlueprint<br/>AnimGraph · StateMachine"]
    BS[BlendSpace] --> ABP
    ABP --> Inst[UAnimInstance]
    Inst -->|본 포즈| SKC[USkeletalMeshComponent]
    Inst -->|Root Motion| Char[ACharacter]
    SKC --> Skin["CPU / GPU 스키닝"]
```

```mermaid
flowchart TB
    EdEng[UEditorEngine] --> LE[Level Editor]
    LE --> VC["FEditorViewportClient::Draw"]
    VC --> Scene["씬 렌더 · SIE"]
    VC --> Tools["레벨 전용 그리기 도구<br/>(그리드 · 기즈모)"]
```

## 빌드 및 실행

1. 서브모듈을 받습니다: `git submodule update --init --recursive`
2. `SlnGenerator.bat`으로 `Hitori.slnx`를 생성합니다.
3. Visual Studio 2022에서 `x64`로 빌드하고 에디터에서 `Hitori.hproject`를 엽니다.

## 저장소 이력

이전: [Week10](https://github.com/Seokwon-Park/Techlab4_Week10_Team3) · 다음: [Week12](https://github.com/Seokwon-Park/Techlab4_Week12_Team8)
