# OpenUSD 학습 회고 (2026-11-30)

**오늘 한 것**
JupyterLab 환경에서 Learn OpenUSD의 Stage → Prim → Attribute → Relationship 챕터를 실습했어요.

**배운 것**
1. **Stage:** 작업 공간이에요. 메모리에서 만들 수도 있고(`CreateInMemory`), 파일로 만들 수도 있어요(`CreateNew`). 변경 사항은 `Save()`나 `Export()`를 해야 파일에 반영돼요.
2. **Layer:** 실제 데이터가 적힌 파일이에요. 스테이지는 루트 레이어를 기본으로 갖고, 서브레이어를 겹쳐서 합친 결과를 보여줘요. 위쪽 레이어가 더 강해요.
3. **Prim:** 스테이지 안의 객체예요. 경로(`/World/Cube`)로 부모-자식 트리를 이뤄요. Scope는 정리용 폴더이고, Xform은 위치를 가진 그룹이에요.
4. **Attribute:** Prim의 값 필드예요(`radius`, `xformOp:translate` 등). `CreateAttribute`로 직접 만든 속성(예: 센서값)도 붙일 수 있어요.
5. **Relationship:** 다른 Prim을 가리키는 참조 필드예요. `proxyPrim`(대역 모델 지정), `material:binding`(재질 공유)처럼 쓰여요.

**한 줄 정리**
> Prim은 객체, Attribute는 값 필드, Relationship은 참조 필드. 그리고 이 정보들이 여러 Layer 파일에 나눠 적혀 Stage에서 합쳐진다.

**아직 헷갈리는 것**
레이어와 Prim 계층이 어떻게 함께 동작하는지예요. composition 챕터에서 직접 파일을 겹쳐보며 확인하기로 해요.

**알게 된 팁**
- `DisplayUSD`가 만드는 `_flattened`, `.glb` 파일은 표시용이라 지워도 돼요.
- 결과는 원본 .usda 텍스트를 기준으로 보고, Finder에서 `Space`를 누르면 3D로 빠르게 확인할 수 있어요.

**다음에 할 것**
composition-basics 챕터에서 레이어 겹치기를 실습해요.
