<html>
<body>
<!--StartFragment--><h1>🎮 2D 게임 엔진 구조, 흐름 정리</h1>

### 📌 개요
<p>이 엔진은 <strong>Component 기반 아키텍처</strong>를 사용하며, <strong>SceneManager</strong>를 중심으로 게임 오브젝트와 컴포넌트를 관리합니다.</p>
<p>렌더링은 <strong>Direct2D</strong>, 입력은 <strong>InputSystem</strong>, 시간은 <strong>TimeSystem</strong>을 통해 처리합니다.</p>
<p>오브젝트 생명주기는 PreUpdate → Update → Render → Release 순으로 진행됩니다.</p>

#
### 🔁 전체 루프 흐름
<h3>1. Application Initialize</h3>
<ul>
<li>윈도우 클라이언트 생성</li>
<li>D2D 렌더러 초기화 (렌더타겟, 브러시, 팩토리 등)</li>
<li>각 시스템 초기화
<ul>
<li><code>SceneManager</code></li>
<li><code>ColliderManager</code></li>
<li><code>InputSystem</code></li>
<li><code>TimeSystem</code></li>
</ul>
</li>
</ul>
<pre><code class="language-cpp">D2DRenderer::GetInstance()-&gt;Initialize(hwnd);
SceneManager::GetInstance()-&gt;Initialize();
InputSystem::GetInstance()-&gt;Initialize();
</code></pre>
<h3>2. Application Run (메인 루프)</h3>
<pre><code class="language-cpp">while (true)
{
    if (PeekMessage(&amp;msg, nullptr, 0, 0, PM_REMOVE))
    {
        if (msg.message == WM_QUIT)
            break;
        TranslateMessage(&amp;msg);
        DispatchMessage(&amp;msg);
    }
    else
    {
        TimeSystem::GetInstance()-&gt;Update();       // DeltaTime 업데이트
        InputSystem::GetInstance()-&gt;Update();      // 키 상태 업데이트
        SceneManager::GetInstance()-&gt;Update();     // 오브젝트 업데이트
        SceneManager::GetInstance()-&gt;Render();     // 렌더링
    }
}
</code></pre>
<h3>3. Application Uninitialize</h3>
<pre><code class="language-cpp">SceneManager::GetInstance()-&gt;Uninitialize();
D2DRenderer::GetInstance()-&gt;Uninitialize();
</code></pre>

#
### 🧠 SceneManager
<h3>오브젝트 흐름</h3>
<ol>
<li><code>CreateGameObject()</code> : Scene에 Oject추가</li>
<li><code>PreUpdate()</code> : Transform 등 필수 Component먼저 업데이트</li>
<li><code>Update()</code> : Component로직 업데이트</li>
<li><code>Render()</code> : SpriteRenderer, Animation 등 RenderComponent 처리</li>
<li><code>Release()</code> : 삭제 예정 Object 정리</li>
</ol>
<pre><code class="language-cpp">void SceneManager::Update()
{
    for (auto obj : _gameObjects)
    {
        obj-&gt;PreUpdate(); // 예: Transform 계산
        obj-&gt;Update();    // 실제 로직 처리
    }
}
</code></pre>

#
### 🔄 전체 Scene 루프
<ul>
<li><strong>ActiveScene</strong>이 있을 경우:
<ul>
<li><code>ColliderManager.Update()</code></li>
<li>각 GameObject의 <code>Update()</code>, <code>Render()</code></li>
<li>각 Component의 <code>Update()</code>, <code>Render()</code></li>
</ul>
</li>
</ul>
<pre><code class="language-cpp">if (_activeScene != nullptr)
{
    ColliderManager::GetInstance()-&gt;Update();

    for (auto obj : _activeScene-&gt;GetObjects())
    {
        obj-&gt;Update();
        obj-&gt;Render();
    }
}
</code></pre>

#
### 🏗️ 엔진 구조 (클래스 구성)
<h3>1. 매니저 &amp; 시스템</h3>

시스템 | 설명
-- | --
SceneManager | Scene 및 GameObject 관리
ColliderManager | 충돌 검사 수행
InputSystem | 키보드 입력 관리
TimeSystem | DeltaTime 계산
D2DRenderer | Direct2D 렌더링
ResourceManager | 폰트, 스프라이트, 애셋 등 리소스 관리


<h3>2. GameObject &amp; Component</h3>
<ul>
<li><code>GameObject</code>는 <code>Component</code>의 집합</li>
<li>주요 Component :
<ul>
<li><code>Transform</code> (위치/회전/스케일)</li>
<li><code>SpriteRenderer</code> (2D 이미지 렌더링)</li>
<li><code>BoxCollider</code> (충돌 박스)</li>
<li><code>LineRenderer</code> (선)</li>
</ul>
</li>
</ul>
<pre><code class="language-cpp">class GameObject
{
    std::vector&lt;Component*&gt; components;
};

class Component
{
protected:
    GameObject* owner;
};
</code></pre>
<ul>
<li>각 Component는 <code>GameObject* owner</code> 가짐</li>
</ul>
<p>GameObject는 Transform과 BoxCollider Component를 기본적으로 가지고 있다</p>
<pre><code class="language-cpp">Transform* transform;
BoxCollider* boxCollider;
</code></pre>
<p>하지만 후에 BoxCollider는 분리해줄 필요가 있다</p>
<p>현재 내 로직에선 다양한 오브젝트를 만들지 않았기 때문에 분리하지 않음</p>
<h3>3. Resource 구조</h3>
<pre><code class="language-cpp">class Resource {};
class Font : public Resource {};
class Sprite : public Resource {};
class AnimAsset : public Resource {};
</code></pre>
<h3>4. enum class</h3>
<ul>
<li><code>eComponentType</code> : Componenet종류 구분</li>
<li><code>eComponentState</code> : Componenet 상태 (Active/Passive)</li>
<li><code>eObjectState</code> : Object 상태 (Active/Passive)</li>
<li><code>eColliderType</code> : 박스 or 원 충돌체</li>
<li><code>eObjectTag</code> : 충돌 필터링을 위한 Tag</li>
<li><code>eResourceType</code> : Font, Sprite 등 Resource구분</li>
</ul>
<pre><code class="language-cpp">enum class eComponentType
{
    Transform, SpriteRenderer, Animation, ...
};
</code></pre>

#
### 🧩 핵심 특징 요약
<ul>
<li>
<p>✅ Component <strong>기반 설계</strong>: 유연하고 확장 쉬움</p>
</li>
<li>
<p>✅ Scene <strong>기반 구조</strong>: 씬별 오브젝트/컴포넌트 관리 용이</p>
</li>
<li>
<p>✅ <strong>충돌 처리 분리</strong>: ColliderManager로 충돌 관리 전담</p> 
<p>                       충돌은 감지만 하고, 처리(반응)는 개별 오브젝트가 함</p> 
</li>
<li>
<p>✅ <strong>PreUpdate / Update / Render / Release</strong> 단계별 라이프사이클</p>
</li>
<li>
<p>✅ <strong>렌더링 분리</strong>: D2D 기반으로 가볍고 간결하게 구성</p>
</li>
</ul>

#
### 📌 다이어그램 요약

> ✔️ 전체 흐름
![전체 흐름](https://github.com/user-attachments/assets/2904b436-6cfd-4095-afe8-e002bd6a5eca)
> ✔️ 클래스 구조 요약
![클래스 구조](https://github.com/user-attachments/assets/a5bfd4e0-ea98-4ef2-a599-c3feb6d5d319)

#
### ✅ 마무리

> 💡엔진을 만들면서 고민했던 부분
<p>엔진을 설계하며 아래와 같은 부분에서 깊은 고민을 했고, 각각의 결정을 통해 현재의 구조가 만들어졌습니다.</p>
<p> </p>

### 1. 🪄 Unity 스타일 라이프사이클: Awake 와 Start / Release 와 Destroy
<p>Unity의 라이프사이클을 참고하되, 필요에 따라 간소화했다.</p>
<ul>
<li><strong>Awake</strong>: 오브젝트/컴포넌트 생성 직후, 의존 관계 초기화</li>
<li><strong>Start</strong>: 모든 컴포넌트가 준비된 이후, 게임 시작 직전 실행</li>
<li><strong>Release</strong>: 오브젝트가 <strong>삭제 예약</strong>되었을 때 자원 정리</li>
<li><strong>Destroy</strong>: 완전히 메모리에서 제거될 때 호출</li>
</ul>
<blockquote>
<p>🎯 Unity의 Start는 본래 컴포넌트 초기화 이후 자동 호출되지만, 이 엔진에서는 <code>Initialize()</code> 함수를 통해 <strong>리소스 로드 및 컴포넌트 추가를 직접 제어</strong>하는 방식을 사용함.</p>
</blockquote>

#
### 2. 🧱 ColliderManager: 충돌 필터링 방식
<p>Unity의 BitFlag방식 대신, enum class 를 활용하여 LayerMask를 <strong>GameTag로 구성</strong>했다.</p>
<ul>
<li><code>enum class eObjectTag { Player, Enemy, Bullet, Wall, ... }</code></li>
<li>충돌 시 두 오브젝트의 태그를 비교하여 처리 여부 결정</li>
</ul>
<blockquote>
<p>🤔 단점은 속도가 느리지만, 현재 프로젝트 스케일에서는 충돌처리가 필요한 오브젝트가 별로 없기때문에 Tag로 식별하였다.</p>
</blockquote>

#
### 3. 📦 ResourceManager: 가볍고 단순하게
<p>복잡한 리소스 관리 대신, 다음과 같은 간단한 방식을 채택:</p>
<ul>
<li>동일 경로의 리소스를 중복 로드하지 않도록 map을 사용하여 캐싱</li>
<li>Sprite, Font, AnimAsset 등은 각각 key와 wstring 경로 기반으로 관리</li>
</ul>
<blockquote>
<p>💭 추후에 ReferenceCount 를 구현하여 자동해제 시스템을 넣고 싶다.</p>
</blockquote>

#
### 4. 🌍 SceneManager : '월드'와 ‘Scene’을 어떻게 관리할 것인가?
<p>초기 설계에서 가장 고민했던 부분으로 Unity의 Scene System을 참고하여 Scene단위로 구성함.</p>
<ul>
<li><strong>하나의 ActiveScene만 동작</strong>하도록 설정</li>
<li>씬 전환은 <code>SceneManager::ChangeScene()</code>을 통해 수행</li>
<li>각 Scene은 자체적으로 오브젝트를 생성, 초기화, 업데이트하며 독립된 루프 구조를 가짐</li>
</ul>
<blockquote>
<p>🧩 씬을 하나의 ‘월드’로 보고, 그 안에서 독립적으로 작동하게 만든 구조.</p>
<p>추후 월드 전이 등 발전시키고 싶다.</p>
</blockquote>

---

### 🧑‍💻 개발자의 생각
<p>이번 엔진 구조는 ‘<strong>지금 필요한 만큼만 구현하고, 나중을 위해 확장 포인트를 남긴다</strong>’는 철학 아래 설계되었습니다. 너무 미리 복잡한 기능을 넣기보다, 최소 단위로 작동하는 시스템들을 먼저 만들고, 실제 게임 개발 과정에서 문제를 겪거나 필요성이 느껴질 때 구조를 확장하였습니다.</p>
<p>💡 완벽보다는, 실행 가능한 구조로 빠르게 설계하고, 이후 <strong>게임 제작을 통해 엔진 보수가 필요하다는 생각을 유도</strong>하여 공부했습니다.</p>
<!-- notionvc: 63aeee70-d994-472d-94f9-1433c679e9ee --><!--EndFragment-->
</body>
</html>