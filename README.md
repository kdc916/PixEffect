# PixEffect - 2D VFX Pixel & Dot Art Generator
[English](#english) | [한국어](#한국어)
---
## English
**PixEffect** is a lightweight, high-performance, standalone web tool designed specifically for game developers and VFX artists. It converts realistic visual effects (VFX) textures, sprite sheets, and transparent elements into stylized **2D Pixel Art**, **Dot Art**, and **Halftone patterns** in real-time.
Built entirely in HTML5, Vanilla CSS, and JavaScript, PixEffect runs completely client-side without any server dependencies, making it offline-ready and secure.
---
### 🌟 Key Features
#### 1. Real-Time Stylization Engine
- **Pixel Art Mode**: Perfect alignment to a grid with binary alpha clamping or soft glow alphas.
- **Sprite Preserve**: Silhouette-protecting sampling that prevents sprite borders from eroding or turning into blocky noise.
- **Comic Halftone Mode**: Generates rotated print-style halftone dots using a mathematically calculated 45-degree angle sampling grid.
- **Custom Dot Shapes**: Choose between **Circle**, **Square**, **Diamond**, and **Organic** (wavy waveforms).
- **Softness & Jitter**: Smooth radial gradients on dots and randomized positional offsets to emulate hand-drawn retro textures.
#### 2. Advanced Post-Processing & VFX Enhancements
- **HDR Exposure Multiplier (Intensity)**: Boosts pixel emission levels to create glowing retro flares and emissive map coordinates.
- **Photoshop-Style Additive Highlights**: Blends bright core highlight layers back onto the pixel art with additive (`lighter`) blend modes for glowing cores.
- **Hardware-Accelerated Bloom**: Extracts highlight pixels above a customizable threshold, applies radial blurring, and overlays it as a glowing volumetric bloom.
- **Color Simplification & Saturation**: Custom quantization steps to reduce colors to retro limits, with contrast and saturation adjustments.
- **Palette Boosts**: Built-in retro gradients such as **Warm Fire**, **Cool Magic**, **Smoke Gray**, **Neon**, and **Pastel Anime**.
#### 3. Native Game Format Support
- **Custom TGA Parser**: Native binary parser for Truevision TGA files (supports 16-bit, 24-bit, 32-bit true colors, RLE compression, and monochrome). VFX artists can drag-and-drop `.tga` source files directly.
#### 4. Interactive VFX Workbench
- **Sync Zoom & Pan**: Mouse wheel zoom and drag-pan to inspect pixel alignments across viewports.
- **Split Slider / Side-by-Side**: Dynamic slider divider using CSS `clip-path` masks, plus side-by-side and processed-only tabs.
- **Quick Presets**: Sidebar selector to instantly load presets like **Fire Dot**, **Smoke Dot**, **Comic Halftone**, **LED Screen Grid**, and **Pixel Glow Orb**.
#### 5. Production Export Pipeline
- **Upscaled Exports**: Export assets at 1x, 2x, or 4x scale without losing pixel-perfect crispness.
- **Auto Trim Empty Bounds**: Automatically crops out unnecessary transparent margins around your sprites.
- **File System Access API**: Uses native system file dialogs (`showSaveFilePicker`) to let you specify target save folders and filenames directly (falls back to the downloads folder on older browsers).
---
### 🚀 How to Run
Since **PixEffect** is a standalone single-file web app, no installation, npm, or local servers are required:
1. Download or clone this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. Drag and drop your VFX texture (`.png`, `.jpg`, `.webp`, or `.tga`) into the input area and start tuning sliders!
---
## 한국어
**PixEffect**는 게임 개발자와 VFX 아티스트를 위해 특별히 설계된 고성능 경량 단독 실행형(Standalone) 웹 도구입니다. 실사형 비주얼 이펙트(VFX) 텍스처, 스프라이트 시트, 투명 레이어 이미지를 실시간으로 스타일리시한 **2D 픽셀 아트**, **도트 아트**, 그리고 **망점(Halftone) 패턴**으로 변환해 줍니다.
HTML5, Vanilla CSS, 순수 JavaScript로 구축되었으며, 서버 통신 없이 100% 클라이언트 브라우저 내에서 안전하게 동작하므로 오프라인 환경에서도 즉시 사용할 수 있습니다.
---
### 🌟 주요 기능
#### 1. 실시간 스타일 변환 엔진
- **픽셀 아트 모드 (Pixel Art)**: 그리드에 완벽하게 정렬된 전통적인 도트 그래픽 구현 및 부드러운 알파 글로우 지원.
- **실루엣 보호 (Sprite Preserve)**: 이펙트 외곽선의 투명도를 분석하여 가장자리가 지저분하게 깎이거나 뭉개지는 현상을 방지하는 특화 샘플링 알고리즘 내장.
- **코믹 하프톤 모드 (Comic Halftone)**: 수학적으로 정밀하게 회전된 45도 각도의 망점 그리드를 생성하여 인쇄물 스타일의 하프톤 패턴 연출.
- **커스텀 도트 모양**: **원형(Circle)**, **사각형(Square)**, **다이아몬드(Diamond)**, **유기적 모양(Organic)** 지원.
- **부드러움 및 지터링 (Softness & Jitter)**: 도트 외곽선에 부드러운 방사형 그라데이션을 먹이거나 무작위 위치 오프셋을 적용해 자연스러운 손그림 텍스처 느낌 구현.
#### 2. 고급 포스트 프로세스 및 이펙트 강화 옵션
- **HDR 노출 배율 (Intensity)**: 픽셀의 발광(Emission) 세기를 극대화하여 네온 플레어 및 이펙트 핵심 코어의 눈부신 효과 재현.
- **포토샵 스타일 에디티브 하이라이트**: 이미지의 밝은 코어 레이어를 픽셀 아트 위에 `Additive(Linear Dodge/Screen)` 블렌딩 방식으로 덧씌워 화사하게 타오르는 효과 생성.
- **하드웨어 가속 블룸 (Bloom)**: 특정 임계치(Threshold) 이상의 하이라이트 영역을 추출, 가속 블러 필터를 입혀 몽환적이고 볼륨감 있는 빛 번짐 효과 구현.
- **색상 단순화 및 대비**: 레트로 기기 한계에 맞춰 색상 단계를 조절하는 양자화(Quantization) 슬라이더와 대비/채도 보정 필터 내장.
- **팔레트 부스트**: **Warm Fire**, **Cool Magic**, **Smoke Gray**, **Neon**, **Pastel Anime** 등 이펙트 맞춤형 프리셋 컬러 맵 제공.
#### 3. 게임 엔진 친화적 파일 포맷 지원
- **자체 TGA 바이너리 파서 내장**: 별도의 라이브러리 없이 16비트, 24비트, 32비트 트루컬러 및 RLE 압축, 모노크롬 포맷의 `.tga` 파일을 직접 파싱합니다. 엔진용 소스 텍스처를 변환 없이 바로 드래그 앤 드롭해 작업할 수 있습니다.
#### 4. 대화형 VFX 워크벤치
- **동기화 줌 & 팬**: 마우스 휠을 통한 확대/축소 및 드래그 화면 이동 시 원본과 변환본 뷰포트가 실시간 동기화되어 정밀한 비교 가능.
- **스플릿 슬라이더 / 사이드 바이 사이드**: CSS `clip-path` 마스크를 이용한 전/후 상태 분할 슬라이더 바와 비교용 사이드 뷰포트 지원.
- **퀵 프리셋**: 사이드바 상단 드롭다운 메뉴를 통해 **Fire Dot**, **Smoke Dot**, **Comic Halftone**, **LED Screen Grid**, **Pixel Glow Orb** 프리셋 즉시 로드 가능.
#### 5. 프로덕션 내보내기 파이프라인
- **업스케일 내보내기**: 도트 텍스처의 선명함이 깨지지 않도록 1배, 2배, 4배 해상도로 정밀하게 스케일업 저장 가능.
- **빈 투명 경계 자동 자르기(Trim Bounds)**: 스프라이트 주변의 무의미한 투명 영역을 스캔하여 타이트하게 잘라낸 텍스처만 추출.
- **File System Access API 지원**: 브라우저 기본 다운로드 외에 운영체제의 파일 저장 창(`showSaveFilePicker`)을 띄워 저장할 폴더 위치와 파일명을 직접 지정 가능 (미지원 브라우저는 기본 다운로드 폴더 자동 대체).
---
### 🚀 사용 방법
**PixEffect**는 단일 HTML 파일로 제작되어 무설치 및 오프라인 환경을 지원합니다:
1. 이 저장소(Repository)를 다운로드하거나 복제(Clone)합니다.
2. `index.html` 파일을 Chrome, Edge, Firefox, Safari 등 최신 웹 브라우저에서 실행합니다.
3. 변환할 VFX 텍스처 파일(`.png`, `.jpg`, `.webp`, `.tga`)을 드래그 앤 드롭하고, 조절 패널을 조작하여 도트 텍스처를 디자인해 보세요!
---
### 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
