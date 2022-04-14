# Terminology
프로젝트 내에서 사용되는 단어들에 대해서 정의한다.

## 주의 사항
단어를 정의할때는 `한국어(영어)` 형태로 표현한다. 

문서를 작성할 때 해당 단어들은 한국어로 작성을 하며 일관성을 위해서 한국어를 앞에 표시한다. 실제 소스코드에서는 영어 표현으로 사용한다.

## 단어 목록

### 기능 요소
- [프로젝트(Project)](#프로젝트project)
- [게임 프로토타입 툴(Game Prototype Tool)](#게임-프로토타입-툴game-prototype-tool)
- [프로토타입(Prototype)](#프로토타입prototype)
- [게임 오브젝트(Game Object)](#게임-오브젝트game-object)
- [게임 모듈(Game Module)](#게임-모듈game-module)
- [에셋(Assets)](#에셋assets)
- [게임 씬(Scene)](#게임-씬scene)
- [프리셋(Presets)](#프리셋presets)
- [게임 모듈 레지스트리(Game Module Registry)](#게임-모듈-레지스트리game-module-registry)
- [에셋 매니저(Asset Manager)](#에셋-매니저asset-manager)
- [게임 오브젝트 매니저(Game Object Manager)](#게임-오브젝트-매니저game-object-manager)
- [게임 씬 매니저(Game Scene Manager)](#게임-씬-매니저game-scene-manager)
- [게임 엔진(Game Engine)](#게임-엔진game-engine)

### UI 요소
- [비주얼 에디터(Visaul Editor)](#비주얼-에디터visaul-editor)
- [비주얼 에디터 캔버스(Visual Editor Canvas)](#비주얼-에디터-캔버스visual-editor-canvas)
- [게임 모듈 리스트(Game Module List)](#게임-모듈-리스트game-module-list)
- [코드 에디터(Code Editor)](#코드-에디터code-editor)
- [씬 에디터(Scene Editor)](#씬-에디터scene-editor)
- [인스펙터 윈도우(Inspector Window)](#인스펙터-윈도우inspector-window)
- [에셋 윈도우(Assets Window)](#에셋-윈도우assets-window)
- [프리셋 윈도우(Presets Window)](#프리셋-윈도우presets-window)
- [계층 윈도우(Hierarchy Window)](#계층-윈도우hierarchy-window)

## 프로젝트(Project)
현재 진행하는 개발 프로젝트를 의미한다.

## 게임 프로토타입 툴(Game Prototype Tool)
현재 진행하는 개발 프로젝트의 산출물 SW를 의미한다.

## 프로토타입(Prototype)
게임 프로토타입 툴에서 생성하여 게임 프로토타입 개발을 진행할 수 있는 하나의 단위를 말한다. 일반적으로 다른 SW에서 말하는 하나의 **프로젝트 단위**라고 볼 수 있다.

프로토타입 내에는 씬, 에셋, 프리셋, 게임 모듈 등 게임 프로토타입을 개발할 수 있는 도구 및 자원이 포함되며 다른 프로토타입과 분리되어 자원을 공유하지 않는다.

다른 프로토타입에서 프로토타입으로 혹은 외부에서 프로토타입 내로 자원을 올리려면 Export/Import 작업을 수행해야 한다.

## 게임 오브젝트(Game Object)
게임 오브젝트는 게임 씬에 삽입되어 게임 프로토타입 상에 표현되는 객체이다. 단, 게임 오브젝트는 실제로 씬에 렌더링되거나, 게임 로직을 구현하지 않으며 단순히 씬에서의 위치, 상태 등의 **값**만 가지게 된다.

실제 렌더링, 게임 로직 등과 같은 루틴들은 게임 오브젝트에 등록된 게임 모듈을 통해 구현된다.

게임 오브젝트는 계층적 구조를 가지며, 하위 계층에 다른 게임 오브젝트를 가질 수 있다.

## 게임 모듈(Game Module)
게임 모듈은 **게임 로직**을 구현하는 하나의 모듈로 게임 오브젝트에 등록되어 게임 프로토타입이 실행되면 해당 게임 로직이 실행된다.

게임 모듈은 비주얼 에디터에는 비주얼 블록 형태로 표현되지만, 내부 구현은 소스 코드로 작성되어 복잡한 게임 로직을 구현할 수 있도록 한다.

## 에셋(Assets)
에셋은 게임내에 Import되는 자원 또는 게임 내에서 생성되어 파일로서 저장되는 자원들을 모두 말한다.

대표적으로 이미지, 3D 모델, 사운드, 셰이더 파일 등이 있다.

## 게임 씬(Scene)
게임 씬은 프로토타입 내에서 화면에 렌더링되고 조작되는 객체들의 집합 단위이다.

게임 씬끼리는 분리되어 게임 씬 끼리의 게임 오브젝트는 공유되지 않지만, 모든 게임 씬은 프로토타입 내에 포함되어 있으므로 에셋, 프리셋, 게임 모듈 레지스트리, 게임 설정 등은 모두 공유한다.

## 프리셋(Presets)
프리셋은 게임 오브젝트의 상태를 캡처하여 저장한 에셋이다.

해당 게임 오브젝트의 변환 정보, 등록된 게임 모듈, 연결 상태, 계층 구조, 의존성 등 모든 상태를 캡처하여 저장한다.

프리셋을 다시 인스턴스화 하여 게임 오브젝트로 생성할 수 있으며 생성된 게임 오브젝트는 캡처된 상태 그대로 생성된다.

## 게임 모듈 레지스트리(Game Module Registry)
게임 모듈 레지스트리는 게임 모듈이 등록되어 있는 목록을 말한다. 

게임 모듈을 프로토타입에서 사용하기 위해서 게임 모듈 레지스트리에 등록되어 있어야 한다.

게임 모듈 레지스트리는 게임 모듈 소스코드를 해석하여 필요한 의존성, 타입 등을 추출하여 메타 데이터로 저장, 모듈의 이름과 고유한 ID 값을 생성한다.

다른 개체에서 게임 모듈 레지스트리에 게임 모듈을 요청하면 해당 게임 모듈의 정보를 반환한다.

## 에셋 매니저(Asset Manager)
에셋 매니저는 프로토타입내에 사용되는 에셋들을 관리한다.

에셋들의 타입, 용량, 고유 ID 등을 관리하며 외부에서 Import되는 자원들을 에셋으로 변환하여 생성한다.

다른 개체에서 에셋 매니저에 에셋을 요청하면 에셋의 자원을 반환한다.

## 게임 오브젝트 매니저(Game Object Manager)
게임 오브젝트 매니저는 게임 씬내에 표현되는 게임 오브젝트들을 관리한다.

게임 오브젝트에 등록된 게임 모듈, 게임 모듈의 의존성, 게임 모듈의 연결성, 게임 오브젝트 계층 구조 등 실제 게임 프로토타입이 실행되기 위한 게임 오브젝트와 게임 모듈을 관리한다.

## 게임 씬 매니저(Game Scene Manager)
게임 씬 매니저는 프로토타입 내에 존재하는 모든 게임 씬들을 관리하고 씬 전환이 이루어질 수 있도록 한다.

## 게임 엔진(Game Engine)
화면에 게임 씬을 렌더링하고 물리를 시물레이션한다. 본 프로젝트에서는 [Babylon.js](https://www.babylonjs.com/) 게임 엔진을 사용한다.

## 비주얼 에디터(Visaul Editor)
![Visual Editor Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/visual-editor.png)

## 게임 모듈 리스트(Game Module List)
![Game Module List Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/visual-editor-module-list.png)

## 코드 에디터(Code Editor)
![Code Editor Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/code-editor.png)

## 씬 에디터(Scene Editor)
![Scene Editor Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/scene-editor.png)

## 인스펙터 윈도우(Inspector Window)
![Inspector Window Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/editor-inspector.png)

## 에셋 윈도우(Assets Window)
![Assets Window Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/editor-assets.png)

## 프리셋 윈도우(Presets Window)
![Presets Window Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/editor-presets.png)

## 게임 설정 윈도우(Game Settings Window)
![Game Settings Window Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/editor-game-settings.png)


## 계층 윈도우(Hierarchy Window)
![Hierarchy Window Image](https://raw.githubusercontent.com/LDobac/lightup-studio/master/docs/editor-hierarchy.png)