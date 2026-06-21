# UE5 Framework Insight

각 문서는 강의 요약이 아니라 직접 소스를 읽고 검증한 분석이다. 검증 안 된 항목은 source-verified로 올리지 않는다.

상태 enum: `not-started` / `drafting` / `source-verified` / `done`

| # | 주제 | 강의 | 상태 |
|---|------|------|------|
| 01 | [언리얼 클래스 구조](01-class-structure.md) | 3 | not-started |
| 02 | [엔진/월드 생성 및 초기화](02-engine-world-init.md) | 4~7 | not-started |
| 03 | [월드 액터 등록 + 계층 정렬](03-actor-registration.md) | 8~11 | not-started |
| 04 | [컴포넌트 등록 과정](04-component-registration.md) | 12~16 | not-started |
| 05 | [PIE / 게임 초기화 / 월드 액터 초기화](05-game-init-pie.md) | 17~25 | not-started |
| 06 | [플레이어/컨트롤러/입력](06-player-controller-input.md) | 26~31 | not-started |
| 07 | [폰 생성 + 빙의 + 월드 시작](07-pawn-possession.md) | 32~42 | not-started |
| 08 | [TickFunction 내부](tick/08-tickfunction-internals.md) | 43~49 | not-started |
| 09 | [Tick 관리자 / 등록](tick/09-tick-managers-register.md) | 50~52 | not-started |
| 10 | [Tick 처리 전체 파이프라인 + 제거](tick/10-tick-pipeline.md) | 53~65 | not-started |
| 11 | [ActorComponent / SceneComponent](component/11-actor-scene-component.md) | 66~73 | not-started |
| 12 | [PrimitiveComponent / 충돌 / Weld](component/12-primitive-component.md) | 74~78 | not-started |
| 13 | [SkeletalMesh / 소켓 트랜스폼](component/13-skeletal-mesh.md) | 79~80 | not-started |
| 14 | [CDO / 오브젝트·서브오브젝트 생성](14-object-construction.md) | 81~84 | not-started |
| 15 | [SpawnActor / 액터 초기화 순서](15-spawn-actor.md) | 85~87 | not-started |
| 16 | [Blueprint / SCS / ExecuteConstruction](16-blueprint-scs.md) | 88~94 | not-started |
| 17 | [카메라 업데이트 / 화면 렌더링](17-render.md) | 95~97 | not-started |
| 18 | [GC 개념 / 도달 가능성 분석](gc/18-gc-reachability.md) | 98~102 | not-started |
| 19 | [객체 정리 / AddToRoot / DestroyActor](gc/19-gc-collection-rooting.md) | 103~105 | not-started |
| 20 | [TObjectPtr / TWeakObjectPtr](20-unreal-pointer.md) | 106~107 | not-started |

각 문서의 표준 양식은 [TEMPLATE.md](TEMPLATE.md) 참고.
