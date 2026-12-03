# three-kingdoms-inn-patches

삼국 군웅객잔(Bevy)이 `[patch.crates-io]`로 받아 쓰는 그래픽 라이브러리 사본입니다. 첫 커밋은 crates.io 원본이고, 그 뒤의 커밋이 패치입니다.

Patched copies of two graphics crates used by a Bevy game through `[patch.crates-io]`. The first commit is the unmodified crates.io source. Every later commit is a patch.

| 폴더 | 원본 | 패치 |
|---|---|---|
| `wgpu-hal` | wgpu-hal 30.0.1 | DX12에서 `IDXGIFactoryMedia`를 DirectComposition 표면 핸들에만 요청합니다. |
| `bevy_render` | bevy_render 0.20.1 | 크기가 0인 창의 표면을 쉬게 하고, `WindowThreadBackends`로 지정한 백엔드의 스왑 체인 호출을 창 스레드에서 처리합니다. |

## 사용

```toml
[patch.crates-io]
bevy_render = { git = "https://github.com/Certy-team/three-kingdoms-inn-patches", rev = "<커밋>" }
wgpu-hal = { git = "https://github.com/Certy-team/three-kingdoms-inn-patches", rev = "<커밋>" }
```

Cargo는 git 의존성을 커밋 해시로 식별하고 공유 `CARGO_HOME`에 한 번만 내려받습니다. 작업 폴더가 여러 개여도 같은 빌드 결과를 재사용합니다.

## 패치를 고칠 때

1. 이 저장소에서 고치고 커밋한 뒤 푸시합니다.
2. 게임 저장소 `Cargo.toml`의 두 `rev`를 새 커밋으로 바꿉니다.
3. 게임 저장소에서 빌드해 `Cargo.lock`을 갱신하고 함께 커밋합니다.

원본 버전을 올릴 때는 새 버전의 crates.io 소스로 폴더를 교체한 커밋을 먼저 만들고, 패치를 그 위에 다시 적용합니다.

## 라이선스

각 폴더의 원본 라이선스를 그대로 따릅니다(MIT 또는 Apache-2.0). 라이선스 파일은 각 폴더에 들어 있습니다.
