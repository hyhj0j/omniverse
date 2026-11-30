# OpenUSD 기초: Stage, Prim, Attribute, Relationship 회고 (2026-11-30)

Learn OpenUSD 노트북 셀을 하나씩 실행하고 질문하면서 배운 것.

## 개념과 이유

**Stage = 작업 공간**
- 파일로 만들거나(`CreateNew`) 메모리에만 둘 수 있음(`CreateInMemory`).
- 왜? 메모리는 빠르고 임시 작업에 좋음. 저장은 `Save()`/`Export()` 할 때만 됨 → 안 보이면 저장 안 한 것.

**Layer = 데이터가 적힌 파일**
- 여러 레이어가 스테이지 전체 위에 겹쳐 쌓이고, 위쪽 레이어가 이김.
- 왜? 모양, 위치, 실시간 값처럼 역할별로 파일을 나눠 따로 고칠 수 있음.

**Prim = 객체**
- 경로(`/World/Cube`)로 부모-자식 트리를 이룸. 타입 = 클래스.
- Scope는 정리용 폴더, Xform은 위치를 가진 그룹(옮기면 자식도 같이 움직임).

**Attribute = 값 필드**
- `radius`, `xformOp:translate` 같은 값. `CreateAttribute`로 내 속성(예: `factory:temperature`)도 붙일 수 있음.
- 왜? 디지털 트윈에서 센서값 같은 데이터를 prim에 직접 담을 수 있음.

**Relationship = 참조 필드**
- 다른 prim을 가리키기만 하고, 무엇을 할지는 읽는 쪽(렌더러)이 정함.
- 예: `proxyPrim`(가벼운 대역 모델), `material:binding`(재질 하나를 여러 prim이 공유).

## 실습 팁
- 셀은 나눠서 하나씩 실행해도 됨(변수 공유). `%%` 매직 셀은 나누지 않기.
- `.usda` 텍스트가 기준. 빠른 3D 확인은 Finder에서 `Space`.
- `DisplayUSD`가 만드는 `_flattened`, `.glb` 파일은 표시용이라 지워도 됨.

## 한 줄 정리
> Prim은 객체, Attribute는 값 필드, Relationship은 참조 필드. 이 정보들이 여러 Layer에 나눠 적혀 Stage에서 합쳐진다.

## 아직 헷갈리는 것 → 다음에 할 것
레이어와 Prim 계층이 어떻게 함께 동작하는지. composition-basics에서 파일을 직접 겹쳐보며 확인하기.
