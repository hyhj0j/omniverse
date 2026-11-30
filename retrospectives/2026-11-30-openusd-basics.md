# OpenUSD 기초: Stage, Prim, Attribute, Relationship 회고 (2026-11-30)

## 오늘 한 것
JupyterLab 환경에서 Learn OpenUSD의 Stage → Prim → Attribute → Relationship 챕터를 실습했어요.
공부하면서 생긴 질문을 Claude에게 물어보고, 답을 들으며 깨달은 것까지 함께 정리했어요.

## 한 줄 정리
> Prim은 객체, Attribute는 값 필드, Relationship은 참조 필드. 그리고 이 정보들이 여러 Layer 파일에 나눠 적혀 Stage에서 합쳐진다.

---

## 1. 실습 환경과 노트북 다루기

**Q. "Example 1: Create a USD File and Load it as a Stage"는 읽기만 하는 건가요, 직접 해보는 건가요?**
- 직접 해보는 실습이에요. `stage-setting` 폴더의 노트북에 실행 가능한 셀이 들어 있어요.

**Q. 노트북 셀 하나를 여러 개로 나눠도 되나요?**
- 돼요. 셀끼리 변수를 공유하니까 나눠서 하나씩 실행하면 이해하기 쉬워요.
- `Ctrl+Shift+-`로 커서 위치에서 셀을 나눌 수 있어요.
- 단, `%%`로 시작하는 매직 셀(예: `%%writefile`)은 셀 전체가 하나의 단위라 나누면 안 돼요.

## 2. Stage

**Q. `print(stage.ExportToString(addSourceFileComment=False))`는 뭘 하나요?**
- 스테이지를 `.usda` 텍스트로 바꿔서 셀 아래에 출력해요. 파일은 만들지 않아요(파일 저장은 `Save()`).
- `addSourceFileComment=False`는 맨 위에 붙는 "어느 파일에서 왔는지" 주석을 빼는 옵션이에요.

**Q. `CreateInMemory()`는 메모리에만 있다는데 왜 파일이 생겼죠?**
- 같은 셀의 `stage.Export("_assets/in_memory_stage.usda")` 줄이 파일을 쓴 거예요.
- 인메모리 스테이지의 장점: 빠르고, 임시 작업에 좋고, 원할 때만 저장할 수 있어요.
  디지털 트윈이라면 실시간 상태는 메모리에서 돌리고 특정 시점만 스냅샷으로 저장하는 식으로 쓸 수 있어요.

**Q. `DefinePrim("/World", "Xform")`을 했는데 usda 파일에 안 보여요.**
- 정의한 뒤에 `Save()`나 `Export()`를 해야 파일에 반영돼요.
- 이미 열어둔 에디터 탭은 자동으로 새로고침되지 않을 수 있어요. 다시 열어서 확인해요.

💡 **깨달은 것**
- Stage는 작업 공간이에요. 디스크에 저장할 수도 있고 메모리에만 둘 수도 있어요.
- 실제 데이터는 Layer(파일)에 적혀 있어요. 스테이지는 루트 레이어 + 서브레이어를 겹쳐서 합친 결과를 보여주고, 위쪽 레이어가 더 강해요.

## 3. 결과 확인 방법 (뷰어)

**Q. usda/usdc 파일은 뭘로 봐야 하나요?**
- 텍스트: JupyterLab이나 VS Code에서 `.usda`를 열어요. 바이너리 `.usdc`는 `usdcat`으로 텍스트로 바꿔 봐요.
- 계층 구조: `usdview`
- 빠른 3D 확인: Finder에서 파일 선택 후 `Space`(macOS Quick Look)
- Xform만 있는 파일은 그릴 도형이 없어서 비어 보이는 게 정상이에요.

**Q. prims.usda를 Finder에서 보니 회색 구가 보여요. 왜죠?**
- macOS가 USD를 기본으로 렌더링할 수 있어요.
- `Sphere` prim은 기본 반지름 1로 그려지고, 타입이 없는 `/hello`는 아무것도 그리지 않아요.

**Q. `DisplayUSD`를 하니 `_flattened-inter.usda`, `_flattened.usda`, `.glb` 파일이 생겼어요.**
- 강의용 헬퍼가 노트북 안 뷰어에 보여주려고 변환한 파일이에요. 지워도 돼요.
- 4개 파일이 조금씩 달라 보이는 건 렌더러마다 면 분할(tessellation)과 조명이 달라서예요. 기준은 항상 원본 `.usda` 텍스트예요.
- 실습하다 보면 이런 부산물 때문에 파일이 24개쯤 쌓이기도 해요.

## 4. Prim

**Q. Prim 관련 API는 어떻게 다른가요?**
- `stage.DefinePrim(path, "Xform")`: 타입 이름을 문자열로 주는 범용 방식
- `UsdGeom.Xform.Define(stage, path)`: 스키마 클래스를 쓰는 방식. 해당 타입 전용 메서드를 바로 쓸 수 있어요.
- `GetChildren()`: 자식 prim 목록, `GetTypeName()`: 타입 이름, `GetProperties()`: 속성(attribute + relationship) 목록

**Q. Scope와 Xform은 뭐가 다른가요?**
- Scope: 위치(transform)가 없는 정리용 폴더
- Xform: 자기 좌표계를 가진 그룹. 옮기면 자식들도 같이 움직여요.
- Scope도 prim 타입의 하나라는 걸 알게 됐어요. UsdGeom의 대표 타입: Xform, Scope, Sphere/Cube/Cylinder 등 기본 도형, Mesh, Points, BasisCurves, Camera, PointInstancer

💡 **깨달은 것**
- "Prim은 객체 같다"고 느꼈는데 맞았어요. 타입 = 클래스, Attribute = 필드, 자식 prim = 하위 객체.

## 5. Layer와 Prim 계층

**Q. 레이어는 Prim 계층 안에서 어디에 위치하나요?** (오늘 가장 헷갈린 것)
- 레이어는 계층 안에 들어가지 않아요. 레이어는 스테이지 전체 위에 겹쳐 쌓이는 파일이고, 각 레이어가 어떤 prim에 대해서든 "의견(opinion)"을 적을 수 있어요.
- 예: `shape.usda`에는 도형을, `move.usda`에는 위치를 적고 두 레이어를 겹치면 하나의 prim이 완성돼요.
- 디지털 트윈 예: 공장 기본 모델 레이어 / 배치 레이어 / 실시간 센서 레이어를 겹쳐 쓰는 식.

## 6. Attribute

**Q. `xformOpOrder (uniform token[])`은 왜 생겼나요?**
- `XformCommonAPI.SetTranslate`가 만들어요. 변환(이동/회전/크기)을 어떤 순서로 적용할지 적은 목록이에요.
- `uniform`은 시간에 따라 변하지 않는 값이라는 뜻이에요.

**Q. 내가 만든 속성을 붙일 수 있나요?**
- 돼요. `prim.CreateAttribute("factory:temperature", Sdf.ValueTypeNames.Float)`처럼 네임스페이스 접두어를 붙여 만들어요.
- 가벼운 메타데이터는 `customData`, 제대로 정의하려면 나중에 커스텀 스키마를 쓰면 돼요.

## 7. Relationship

**Q. proxyPrim 예제는 어떻게 동작하나요?**
- `purpose`를 `render`(고해상도)와 `proxy`(가벼운 대역)로 나눠요.
- `GetProxyPrimRel().SetTargets(...)`로 HiRes 모델이 Proxy를 가리키게 연결해요.
- `ComputeProxyPrim()`은 `(proxyPrim, renderPrim)` 튜플이나 `None`을 돌려줘요. (예제 코드 주석에 `Usd.Prim`을 반환한다고 적힌 건 정확하지 않아요.)

**Q. Material binding 예제는요?**
- 재질은 `/World/Looks`에 한 번만 정의하고, Material 안에 Shader를 둬요.
- `Bind`를 하면 `rel material:binding`이 생겨요. 재질 하나를 여러 prim이 공유하니까, 재질을 바꾸면 연결된 prim이 모두 바뀌어요.

💡 **깨달은 것**
- 처음엔 "Relationship은 함수 호출 매핑 같다"고 생각했어요.
- 더 정확히는 참조(포인터)예요. Relationship은 가리키기만 하고, 그걸 읽는 쪽(렌더러, 뷰어)이 무엇을 할지 정해요.

---

## 최종 정리
| 개념 | 프로그래밍 비유 | 예 |
|---|---|---|
| Stage | 작업 공간 | `CreateNew`, `CreateInMemory` |
| Layer | 데이터가 적힌 파일 (겹쳐 쌓임) | 루트 레이어, 서브레이어 |
| Prim | 객체 | `/World/Cube` |
| Attribute | 값 필드 | `radius`, `xformOp:translate` |
| Relationship | 참조 필드 | `proxyPrim`, `material:binding` |

## 아직 헷갈리는 것
레이어와 Prim 계층이 어떻게 함께 동작하는지예요. "레이어는 계층 위에 겹쳐지는 파일"이라는 설명은 들었지만 아직 손에 잡히지는 않아요. composition 챕터에서 직접 파일을 겹쳐보며 확인하기로 해요.

## 다음에 할 것
composition-basics 챕터에서 레이어 겹치기를 실습해요.
