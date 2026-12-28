# Moon-Jumper

**[브라우저에서 바로 플레이 · Play in your browser](https://t9t9.github.io/Moon-Jumper/)**　|　[20초 플레이 영상 · Gameplay MP4](media/Moon-Jumper.mp4)

<a href="https://t9t9.github.io/Moon-Jumper/"><img src="media/gameplay.gif" width="800" height="450" alt="A red-caped astronaut jumps across lunar cliffs and catches a rocket boost"></a>

## 달을 건너는 작은 우주인

달 기지에서 멀리 떨어진 절벽 끝에 빨간 깃발이 펄럭입니다. 빨간 망토를 두른 작은 우주인이 그곳까지 갈 수 있도록 도와주세요. 달의 낮은 중력 덕분에 한 번의 점프로 깊은 틈을 건널 수 있습니다. 가장 멀리 뛰는 길과 별을 가장 많이 모으는 길은 다릅니다. 18개 구간에 흩어진 별 66개를 모두 모을 수 있을까요?

- 시작 화면에서 **한글**을 선택하세요. 왼쪽 마우스 버튼, 스페이스바 또는 모바일 점프 버튼을 길게 누르면 힘이 차고 방향이 바뀝니다. 청록색 궤적이 다음 발판에 닿을 때 놓으세요.
- 로켓을 잡으면 3초 동안 자동으로 가속합니다. 유성 경고가 뜨면 발판에서 기다리세요. 유성에 맞으면 최근 체크포인트로 돌아가며 이미 모은 별은 남습니다.
- 완주 기록은 모은 별의 수로 비교합니다. 별이 같으면 더 빨리 도착한 기록이 남습니다.

### 개발 이야기

모바일 업데이트로 실행 파일이 8.93MB에서 3.31MB로 줄었습니다. 세로로 시작하면 가로 배경은 화면을 돌릴 때 불러옵니다. 새 타이틀 화면에서 언어를 선택하고 바로 시작해 보세요.

떠 있는 발판 사이의 거리를 익힐 수 있도록 조준선과 실제 착지에 같은 물리 계산을 사용했습니다. 중력은 1.62 m/s²로 설정했고, 초당 120회 움직임을 계산합니다. Rust로 점프와 카메라 추적을, C++로 로켓과 유성의 불꽃을 구현해 WebAssembly로 묶었습니다. 서로 다른 속도로 흐르는 달 표면과 밤하늘, 우주인의 여섯 가지 자세를 Canvas 2D로 합성했습니다.

## A little astronaut on the Moon

A red flag flies on a distant ledge beyond the lunar base. Guide a tiny astronaut in a red cape across 18 stretches of broken rock. Low gravity lets you clear a crater in a single leap, but the longest jump can carry you right past a star. Can you bring all 66 to the flag?

- Hold the left mouse button, Space, or **JUMP** on a touch screen. Release when the cyan arc reaches the next ledge.
- Catch a rocket for three seconds of thrust. Wait on a ledge when the meteor warning appears. A hit sends you back to the last checkpoint with your stars intact.
- Your best run is ranked by stars collected, then by time. Pause to change languages or adjust graphics quality.

### Development

The mobile update shrinks the playable file from 8.93 MB to 3.31 MB. Start in portrait and the game waits until you rotate your phone to decode the wide background. Choose your language on the redesigned title screen.

The aiming arc and the landing check share the same trajectory calculation. The simulation runs at 120 steps per second under lunar gravity of 1.62 m/s². Rust handles ballistics and camera tracking, and C++ generates the rocket exhaust and meteor flames. Both run through WebAssembly. Canvas 2D combines six astronaut poses with layers of lunar terrain that move at different speeds.

## 플레이 장면 · Gameplay gallery

| 01 · 충전 / Charge | 02 · 도약 / Liftoff |
|---|---|
| ![Charge](media/01-charge.png) | ![Liftoff](media/02-jump.png) |
| **03 · 로켓 / Rocket** | **04 · 추진 / Boost** |
| ![Rocket](media/03-rocket.png) | ![Boost](media/04-boost.png) |
| **05 · 체크포인트 / Checkpoint** | **06 · 유성 경고 / Warning** |
| ![Checkpoint](media/05-checkpoint.png) | ![Warning](media/06-warning.png) |
| **07 · 유성 / Meteor** | **08 · 능선 / Ridge** |
| ![Meteor](media/07-meteor.png) | ![Ridge](media/08-ridge.png) |
| **09 · 바위 아치 / Rock arch** | **10 · 지구 / Earthrise** |
| ![Arch](media/09-arch.png) | ![Earth](media/10-earth.png) |
| **11 · 마지막 점프 / Final jump** | **12 · 별 66개 완주 / All 66 stars** |
| ![Flag](media/11-flag.png) | ![Finish](media/12-finish.png) |

## 크레딧 · Credits

- Original soundtrack · *Lunar Tides*, generated with Sound. Backgrounds and sprites created with OpenAI image generation.
- [Kenney Impact Sounds](https://kenney.nl/assets/impact-sounds), [Sci-Fi Sounds](https://kenney.nl/assets/sci-fi-sounds), [Interface Sounds](https://kenney.nl/assets/interface-sounds) · CC0
- [Jua](https://fonts.google.com/specimen/Jua) and [Lilita One](https://fonts.google.com/specimen/Lilita+One) · SIL Open Font License 1.1. License notices are embedded in the playable HTML.

이 저장소에는 실행용 빌드와 공개 자료만 포함되어 있습니다. This repository contains the playable build and release media. The development sources are private.
