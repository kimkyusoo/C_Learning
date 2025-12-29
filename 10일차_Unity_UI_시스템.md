# 10일차: Unity UI 시스템

## 학습 목표
- Canvas와 UI 요소 이해
- Text, Button, Image 활용
- UI 이벤트 처리
- 체력바, 점수 시스템 구현
- **앵커(Anchor)와 반응형 UI 디자인**
- 게임 메뉴와 HUD 제작

---

## 0. UI 디자인 기초

게임 UI는 플레이어와 게임 간의 소통 창구입니다.

### 좋은 게임 UI의 특징

```
1. 직관적: 설명 없이도 이해 가능
2. 일관성: 같은 기능은 같은 위치/디자인
3. 피드백: 버튼 클릭 시 반응
4. 가독성: 충분한 크기와 명확한 색상 대비
5. 최소화: 필요한 정보만 표시
```

### UI 레이아웃 원칙

```
화면 구성:
┌─────────────────────────────┐
│ 상단: 점수, 시간, 웨이브     │  ← 정보
├─────────────────────────────┤
│                             │
│         게임 화면            │  ← 메인
│                             │
├─────────────────────────────┤
│ 하단: 스킬, 버튼, 미니맵     │  ← 조작
└─────────────────────────────┘

좌/우: 체력바, 미니맵 등 보조 정보
중앙: 크로스헤어, 중요 알림
```

---

## 1. Canvas - UI의 기본

Canvas는 모든 UI 요소의 부모입니다.

### Canvas 생성

```
Hierarchy 우클릭 > UI > Canvas
```

자동으로 생성되는 것:
- **Canvas**: UI 컨테이너
- **EventSystem**: UI 이벤트 처리

### Canvas 렌더 모드

```csharp
Canvas canvas = GetComponent<Canvas>();

// 1. Screen Space - Overlay: 화면 최상단에 표시 (가장 많이 사용)
canvas.renderMode = RenderMode.ScreenSpaceOverlay;

// 2. Screen Space - Camera: 카메라 기준 표시
canvas.renderMode = RenderMode.ScreenSpaceCamera;
canvas.worldCamera = Camera.main;

// 3. World Space: 3D 공간에 배치 (간판, 체력바 등)
canvas.renderMode = RenderMode.WorldSpace;
```

---

## 1.5 앵커(Anchor) 시스템 - 반응형 UI의 핵심

앵커는 UI 요소가 화면 크기 변화에 어떻게 반응할지 결정합니다.

### 앵커 기본 이해

```
앵커 포인트:
- Min (0, 0): 좌하단
- Max (1, 1): 우상단

예시:
┌─────────────┐
│ (0,1)  (1,1)│ ← 좌상, 우상
│      UI     │
│ (0,0)  (1,0)│ ← 좌하, 우하
└─────────────┘
```

### 주요 앵커 프리셋

```csharp
// Inspector의 Anchor Presets (Alt+Shift+클릭으로 위치도 함께 설정)

// 1. 좌상단 고정
anchorMin = new Vector2(0, 1);
anchorMax = new Vector2(0, 1);
pivot = new Vector2(0, 1);

// 2. 중앙 고정
anchorMin = new Vector2(0.5f, 0.5f);
anchorMax = new Vector2(0.5f, 0.5f);
pivot = new Vector2(0.5f, 0.5f);

// 3. 좌우 늘리기 (상단바)
anchorMin = new Vector2(0, 1);
anchorMax = new Vector2(1, 1);

// 4. 전체 화면 채우기
anchorMin = new Vector2(0, 0);
anchorMax = new Vector2(1, 1);
```

### 실전 예시: 반응형 체력바

```csharp
using UnityEngine;

public class ResponsiveHealthBar : MonoBehaviour
{
    void Start()
    {
        RectTransform rect = GetComponent<RectTransform>();
        
        // 화면 상단에 고정, 좌우 여백 50px
        rect.anchorMin = new Vector2(0, 1);  // 좌상단
        rect.anchorMax = new Vector2(1, 1);  // 우상단
        rect.pivot = new Vector2(0.5f, 1);   // 중앙 상단
        
        rect.offsetMin = new Vector2(50, -50);   // 왼쪽, 아래 여백
        rect.offsetMax = new Vector2(-50, -20);  // 오른쪽, 위 여백
        
        // 이제 화면 크기가 변해도 자동으로 조정됨!
    }
}
```

### Safe Area (모바일 노치 대응)

```csharp
using UnityEngine;

public class SafeAreaFitter : MonoBehaviour
{
    void Start()
    {
        ApplySafeArea();
    }
    
    void ApplySafeArea()
    {
        Rect safeArea = Screen.safeArea;
        RectTransform rect = GetComponent<RectTransform>();
        
        Vector2 anchorMin = safeArea.position;
        Vector2 anchorMax = safeArea.position + safeArea.size;
        
        anchorMin.x /= Screen.width;
        anchorMin.y /= Screen.height;
        anchorMax.x /= Screen.width;
        anchorMax.y /= Screen.height;
        
        rect.anchorMin = anchorMin;
        rect.anchorMax = anchorMax;
        
        Debug.Log("Safe Area 적용: " + safeArea);
    }
}
```

---

## 2. 기본 UI 요소

### Text (TextMeshPro 권장)

```csharp
using UnityEngine.UI;
using TMPro;  // TextMeshPro

public class UIManager : MonoBehaviour
{
    // 기본 Text
    public Text scoreText;
    
    // TextMeshPro (더 선명)
    public TextMeshProUGUI scoreTextTMP;
    
    void Start()
    {
        // Text 변경
        scoreText.text = "점수: 0";
        
        // TextMeshPro 변경
        scoreTextTMP.text = "점수: 0";
        scoreTextTMP.fontSize = 36;
        scoreTextTMP.color = Color.white;
    }
}
```

### Button

```csharp
using UnityEngine.UI;

public class ButtonManager : MonoBehaviour
{
    public Button startButton;
    public Button quitButton;
    
    void Start()
    {
        // 버튼 클릭 이벤트 등록
        startButton.onClick.AddListener(OnStartButtonClick);
        quitButton.onClick.AddListener(OnQuitButtonClick);
    }
    
    void OnStartButtonClick()
    {
        Debug.Log("게임 시작!");
    }
    
    void OnQuitButtonClick()
    {
        Debug.Log("게임 종료!");
        Application.Quit();
    }
}
```

### Image

```csharp
using UnityEngine.UI;

public class ImageManager : MonoBehaviour
{
    public Image healthBarFill;
    public Image playerIcon;
    public Sprite newIcon;
    
    void Start()
    {
        // 이미지 색상 변경
        healthBarFill.color = Color.green;
        
        // 투명도 조절
        Color c = healthBarFill.color;
        c.a = 0.5f;  // 50% 투명
        healthBarFill.fillAmount = 0.75f;  // 75% 채움
        
        // 스프라이트 변경
        playerIcon.sprite = newIcon;
    }
}
```

### Slider (슬라이더)

```csharp
using UnityEngine.UI;

public class SliderManager : MonoBehaviour
{
    public Slider healthSlider;
    public Slider volumeSlider;
    
    void Start()
    {
        // 슬라이더 값 설정
        healthSlider.minValue = 0;
        healthSlider.maxValue = 100;
        healthSlider.value = 75;
        
        // 슬라이더 이벤트
        volumeSlider.onValueChanged.AddListener(OnVolumeChanged);
    }
    
    void OnVolumeChanged(float value)
    {
        Debug.Log("볼륨: " + value);
    }
}
```

---

## 3. RectTransform

UI 요소의 위치와 크기를 관리합니다.

```csharp
RectTransform rectTransform = GetComponent<RectTransform>();

// 위치
rectTransform.anchoredPosition = new Vector2(100, 50);

// 크기
rectTransform.sizeDelta = new Vector2(200, 100);

// 앵커 (부모 기준 위치)
rectTransform.anchorMin = new Vector2(0, 0);  // 좌하단
rectTransform.anchorMax = new Vector2(1, 1);  // 우상단

// 피벗 (회전/크기 중심점)
rectTransform.pivot = new Vector2(0.5f, 0.5f);  // 중앙
```

---

## 4. 레이아웃 컴포넌트

UI 요소를 자동으로 정렬합니다.

### Horizontal Layout Group (가로 정렬)

```
GameObject에 추가: Horizontal Layout Group
```

### Vertical Layout Group (세로 정렬)

```
GameObject에 추가: Vertical Layout Group
```

### Grid Layout Group (그리드 정렬)

```
GameObject에 추가: Grid Layout Group
```

---

## 5. UI 애니메이션

```csharp
using UnityEngine;
using System.Collections;

public class UIAnimator : MonoBehaviour
{
    public RectTransform panel;
    
    // 페이드 인
    public IEnumerator FadeIn(CanvasGroup canvasGroup, float duration)
    {
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            canvasGroup.alpha = Mathf.Lerp(0, 1, elapsed / duration);
            yield return null;
        }
        
        canvasGroup.alpha = 1;
    }
    
    // 슬라이드 인 (왼쪽에서)
    public IEnumerator SlideIn(RectTransform rect, float duration)
    {
        Vector2 startPos = new Vector2(-1000, rect.anchoredPosition.y);
        Vector2 endPos = new Vector2(0, rect.anchoredPosition.y);
        
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            rect.anchoredPosition = Vector2.Lerp(startPos, endPos, elapsed / duration);
            yield return null;
        }
        
        rect.anchoredPosition = endPos;
    }
}
```

---

## 실전 예시: 게임 UI 시스템

완전한 게임 UI를 구현한 예시입니다.

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using System.Collections;

// ========== UI 매니저 ==========
public class GameUIManager : MonoBehaviour
{
    [Header("HUD")]
    public Slider healthSlider;
    public TextMeshProUGUI healthText;
    public TextMeshProUGUI scoreText;
    public TextMeshProUGUI ammoText;
    public TextMeshProUGUI waveText;
    
    [Header("메뉴")]
    public GameObject mainMenuPanel;
    public GameObject pauseMenuPanel;
    public GameObject gameOverPanel;
    
    [Header("게임 오버 UI")]
    public TextMeshProUGUI finalScoreText;
    public TextMeshProUGUI highScoreText;
    
    [Header("설정")]
    public Slider volumeSlider;
    public Toggle fullscreenToggle;
    
    // 게임 상태
    private int currentScore = 0;
    private int highScore = 0;
    private int currentWave = 1;
    private bool isPaused = false;
    
    void Start()
    {
        // 초기화
        highScore = PlayerPrefs.GetInt("HighScore", 0);
        
        // 메인 메뉴 표시
        ShowMainMenu();
        
        // 버튼 이벤트 등록
        SetupButtons();
        
        Debug.Log("=== 게임 UI 시스템 ===");
        Debug.Log("ESC: 일시정지 | H: 체력 감소 (테스트)");
        Debug.Log("S: 점수 추가 (테스트)\n");
    }
    
    void Update()
    {
        // ESC로 일시정지
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            TogglePause();
        }
        
        // 테스트 키
        if (Input.GetKeyDown(KeyCode.H))
        {
            UpdateHealth(-10f);
        }
        
        if (Input.GetKeyDown(KeyCode.S))
        {
            AddScore(100);
        }
    }
    
    // ========== 버튼 설정 ==========
    void SetupButtons()
    {
        // 메인 메뉴 버튼
        Transform mainMenu = mainMenuPanel.transform;
        
        Button startButton = mainMenu.Find("StartButton")?.GetComponent<Button>();
        if (startButton != null)
            startButton.onClick.AddListener(StartGame);
        
        Button quitButton = mainMenu.Find("QuitButton")?.GetComponent<Button>();
        if (quitButton != null)
            quitButton.onClick.AddListener(QuitGame);
        
        // 일시정지 메뉴 버튼
        Transform pauseMenu = pauseMenuPanel.transform;
        
        Button resumeButton = pauseMenu.Find("ResumeButton")?.GetComponent<Button>();
        if (resumeButton != null)
            resumeButton.onClick.AddListener(ResumeGame);
        
        Button mainMenuButton = pauseMenu.Find("MainMenuButton")?.GetComponent<Button>();
        if (mainMenuButton != null)
            mainMenuButton.onClick.AddListener(BackToMainMenu);
        
        // 게임 오버 버튼
        Transform gameOverMenu = gameOverPanel.transform;
        
        Button restartButton = gameOverMenu.Find("RestartButton")?.GetComponent<Button>();
        if (restartButton != null)
            restartButton.onClick.AddListener(RestartGame);
        
        Button gameOverMainMenuButton = gameOverMenu.Find("MainMenuButton")?.GetComponent<Button>();
        if (gameOverMainMenuButton != null)
            gameOverMainMenuButton.onClick.AddListener(BackToMainMenu);
    }
    
    // ========== 메뉴 표시 ==========
    void ShowMainMenu()
    {
        mainMenuPanel.SetActive(true);
        pauseMenuPanel.SetActive(false);
        gameOverPanel.SetActive(false);
        
        Time.timeScale = 0f;  // 게임 정지
    }
    
    void ShowPauseMenu()
    {
        pauseMenuPanel.SetActive(true);
        Time.timeScale = 0f;
        isPaused = true;
    }
    
    void HidePauseMenu()
    {
        pauseMenuPanel.SetActive(false);
        Time.timeScale = 1f;
        isPaused = false;
    }
    
    void ShowGameOver()
    {
        gameOverPanel.SetActive(true);
        
        // 최종 점수 표시
        finalScoreText.text = "점수: " + currentScore;
        
        // 최고 점수 갱신
        if (currentScore > highScore)
        {
            highScore = currentScore;
            PlayerPrefs.SetInt("HighScore", highScore);
            highScoreText.text = "★ 신기록! ★\n최고 점수: " + highScore;
        }
        else
        {
            highScoreText.text = "최고 점수: " + highScore;
        }
        
        Time.timeScale = 0f;
    }
    
    // ========== 게임 제어 ==========
    void StartGame()
    {
        Debug.Log("[게임 시작]");
        
        mainMenuPanel.SetActive(false);
        Time.timeScale = 1f;
        
        // 게임 초기화
        currentScore = 0;
        currentWave = 1;
        
        UpdateHealth(100f);
        UpdateScore(0);
        UpdateAmmo(30, 90);
        UpdateWave(1);
    }
    
    void TogglePause()
    {
        if (mainMenuPanel.activeSelf || gameOverPanel.activeSelf)
            return;
        
        if (isPaused)
            ResumeGame();
        else
            ShowPauseMenu();
    }
    
    void ResumeGame()
    {
        Debug.Log("[게임 재개]");
        HidePauseMenu();
    }
    
    void RestartGame()
    {
        Debug.Log("[게임 재시작]");
        
        gameOverPanel.SetActive(false);
        StartGame();
    }
    
    void BackToMainMenu()
    {
        Debug.Log("[메인 메뉴로]");
        
        pauseMenuPanel.SetActive(false);
        gameOverPanel.SetActive(false);
        ShowMainMenu();
    }
    
    void QuitGame()
    {
        Debug.Log("[게임 종료]");
        Application.Quit();
        
        #if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
        #endif
    }
    
    // ========== HUD 업데이트 ==========
    
    public void UpdateHealth(float health)
    {
        // 슬라이더 업데이트
        if (healthSlider != null)
        {
            healthSlider.value = health;
            
            // 체력에 따라 색상 변경
            Image fillImage = healthSlider.fillRect.GetComponent<Image>();
            if (fillImage != null)
            {
                if (health > 60)
                    fillImage.color = Color.green;
                else if (health > 30)
                    fillImage.color = Color.yellow;
                else
                    fillImage.color = Color.red;
            }
        }
        
        // 텍스트 업데이트
        if (healthText != null)
        {
            healthText.text = $"{health:F0}/100";
        }
        
        // 체력이 0이면 게임 오버
        if (health <= 0)
        {
            ShowGameOver();
        }
    }
    
    public void UpdateScore(int score)
    {
        currentScore = score;
        
        if (scoreText != null)
        {
            scoreText.text = "점수: " + currentScore.ToString("N0");
        }
    }
    
    public void AddScore(int points)
    {
        UpdateScore(currentScore + points);
        
        // 점수 증가 애니메이션
        StartCoroutine(ScorePopup(points));
    }
    
    IEnumerator ScorePopup(int points)
    {
        if (scoreText == null)
            yield break;
        
        Vector3 originalScale = scoreText.transform.localScale;
        
        // 확대
        for (float t = 0; t < 0.2f; t += Time.unscaledDeltaTime)
        {
            scoreText.transform.localScale = originalScale * (1 + t * 0.5f);
            yield return null;
        }
        
        // 축소
        for (float t = 0; t < 0.2f; t += Time.unscaledDeltaTime)
        {
            scoreText.transform.localScale = Vector3.Lerp(originalScale * 1.1f, originalScale, t / 0.2f);
            yield return null;
        }
        
        scoreText.transform.localScale = originalScale;
    }
    
    public void UpdateAmmo(int current, int max)
    {
        if (ammoText != null)
        {
            ammoText.text = $"탄약: {current}/{max}";
            
            // 탄약이 적으면 색상 변경
            if (current <= 5)
                ammoText.color = Color.red;
            else
                ammoText.color = Color.white;
        }
    }
    
    public void UpdateWave(int wave)
    {
        currentWave = wave;
        
        if (waveText != null)
        {
            waveText.text = $"웨이브 {wave}";
        }
        
        // 웨이브 시작 알림
        StartCoroutine(ShowWaveNotification(wave));
    }
    
    IEnumerator ShowWaveNotification(int wave)
    {
        if (waveText == null)
            yield break;
        
        // 확대 애니메이션
        Vector3 originalScale = waveText.transform.localScale;
        Color originalColor = waveText.color;
        
        for (float t = 0; t < 1f; t += Time.unscaledDeltaTime)
        {
            waveText.transform.localScale = originalScale * (1 + Mathf.Sin(t * Mathf.PI * 2) * 0.2f);
            yield return null;
        }
        
        waveText.transform.localScale = originalScale;
    }
}

// ========== UI 생성 헬퍼 ==========
public class UICreator : MonoBehaviour
{
    void Start()
    {
        CreateGameUI();
    }
    
    void CreateGameUI()
    {
        // Canvas 생성
        GameObject canvasObj = new GameObject("GameCanvas");
        Canvas canvas = canvasObj.AddComponent<Canvas>();
        canvas.renderMode = RenderMode.ScreenSpaceOverlay;
        
        CanvasScaler scaler = canvasObj.AddComponent<CanvasScaler>();
        scaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
        scaler.referenceResolution = new Vector2(1920, 1080);
        
        canvasObj.AddComponent<GraphicRaycaster>();
        
        // HUD 패널
        CreateHUD(canvasObj.transform);
        
        // 메인 메뉴
        CreateMainMenu(canvasObj.transform);
        
        // 일시정지 메뉴
        CreatePauseMenu(canvasObj.transform);
        
        // 게임 오버 패널
        CreateGameOverPanel(canvasObj.transform);
        
        // UI 매니저 추가
        GameUIManager uiManager = canvasObj.AddComponent<GameUIManager>();
        
        Debug.Log("UI 생성 완료!");
    }
    
    void CreateHUD(Transform parent)
    {
        // 체력 슬라이더
        CreateHealthBar(parent);
        
        // 점수 텍스트
        CreateScoreText(parent);
    }
    
    void CreateHealthBar(Transform parent)
    {
        GameObject sliderObj = new GameObject("HealthSlider");
        sliderObj.transform.SetParent(parent);
        
        RectTransform rect = sliderObj.AddComponent<RectTransform>();
        rect.anchorMin = new Vector2(0, 1);
        rect.anchorMax = new Vector2(0, 1);
        rect.pivot = new Vector2(0, 1);
        rect.anchoredPosition = new Vector2(20, -20);
        rect.sizeDelta = new Vector2(300, 30);
        
        Slider slider = sliderObj.AddComponent<Slider>();
        slider.minValue = 0;
        slider.maxValue = 100;
        slider.value = 100;
        
        // Background
        GameObject bg = new GameObject("Background");
        bg.transform.SetParent(sliderObj.transform);
        RectTransform bgRect = bg.AddComponent<RectTransform>();
        bgRect.anchorMin = Vector2.zero;
        bgRect.anchorMax = Vector2.one;
        bgRect.sizeDelta = Vector2.zero;
        Image bgImage = bg.AddComponent<Image>();
        bgImage.color = new Color(0.2f, 0.2f, 0.2f);
        
        // Fill Area
        GameObject fillArea = new GameObject("Fill Area");
        fillArea.transform.SetParent(sliderObj.transform);
        RectTransform fillAreaRect = fillArea.AddComponent<RectTransform>();
        fillAreaRect.anchorMin = Vector2.zero;
        fillAreaRect.anchorMax = Vector2.one;
        fillAreaRect.sizeDelta = Vector2.zero;
        
        // Fill
        GameObject fill = new GameObject("Fill");
        fill.transform.SetParent(fillArea.transform);
        RectTransform fillRect = fill.AddComponent<RectTransform>();
        fillRect.anchorMin = Vector2.zero;
        fillRect.anchorMax = Vector2.one;
        fillRect.sizeDelta = Vector2.zero;
        Image fillImage = fill.AddComponent<Image>();
        fillImage.color = Color.green;
        
        slider.fillRect = fillRect;
    }
    
    void CreateScoreText(Transform parent)
    {
        GameObject textObj = new GameObject("ScoreText");
        textObj.transform.SetParent(parent);
        
        RectTransform rect = textObj.AddComponent<RectTransform>();
        rect.anchorMin = new Vector2(1, 1);
        rect.anchorMax = new Vector2(1, 1);
        rect.pivot = new Vector2(1, 1);
        rect.anchoredPosition = new Vector2(-20, -20);
        rect.sizeDelta = new Vector2(300, 50);
        
        TextMeshProUGUI text = textObj.AddComponent<TextMeshProUGUI>();
        text.text = "점수: 0";
        text.fontSize = 36;
        text.alignment = TextAlignmentOptions.Right;
        text.color = Color.white;
    }
    
    void CreateMainMenu(Transform parent)
    {
        GameObject panel = CreatePanel("MainMenuPanel", parent);
        
        // 타이틀
        CreateText("Title", "게임 타이틀", panel.transform, new Vector2(0, 100), 72);
        
        // 시작 버튼
        CreateButton("StartButton", "게임 시작", panel.transform, new Vector2(0, 0));
        
        // 종료 버튼
        CreateButton("QuitButton", "종료", panel.transform, new Vector2(0, -80));
    }
    
    void CreatePauseMenu(Transform parent)
    {
        GameObject panel = CreatePanel("PauseMenuPanel", parent);
        panel.SetActive(false);
        
        CreateText("PauseTitle", "일시정지", panel.transform, new Vector2(0, 100), 60);
        CreateButton("ResumeButton", "계속하기", panel.transform, new Vector2(0, 0));
        CreateButton("MainMenuButton", "메인 메뉴", panel.transform, new Vector2(0, -80));
    }
    
    void CreateGameOverPanel(Transform parent)
    {
        GameObject panel = CreatePanel("GameOverPanel", parent);
        panel.SetActive(false);
        
        CreateText("GameOverTitle", "게임 오버", panel.transform, new Vector2(0, 150), 72);
        CreateText("FinalScoreText", "점수: 0", panel.transform, new Vector2(0, 50), 48);
        CreateText("HighScoreText", "최고 점수: 0", panel.transform, new Vector2(0, 0), 36);
        CreateButton("RestartButton", "다시 시작", panel.transform, new Vector2(0, -80));
        CreateButton("MainMenuButton", "메인 메뉴", panel.transform, new Vector2(0, -160));
    }
    
    GameObject CreatePanel(string name, Transform parent)
    {
        GameObject panel = new GameObject(name);
        panel.transform.SetParent(parent);
        
        RectTransform rect = panel.AddComponent<RectTransform>();
        rect.anchorMin = Vector2.zero;
        rect.anchorMax = Vector2.one;
        rect.sizeDelta = Vector2.zero;
        
        Image image = panel.AddComponent<Image>();
        image.color = new Color(0, 0, 0, 0.8f);
        
        return panel;
    }
    
    GameObject CreateButton(string name, string text, Transform parent, Vector2 position)
    {
        GameObject buttonObj = new GameObject(name);
        buttonObj.transform.SetParent(parent);
        
        RectTransform rect = buttonObj.AddComponent<RectTransform>();
        rect.anchoredPosition = position;
        rect.sizeDelta = new Vector2(300, 60);
        
        Image image = buttonObj.AddComponent<Image>();
        image.color = new Color(0.2f, 0.6f, 1f);
        
        Button button = buttonObj.AddComponent<Button>();
        
        // 버튼 텍스트
        GameObject textObj = new GameObject("Text");
        textObj.transform.SetParent(buttonObj.transform);
        
        RectTransform textRect = textObj.AddComponent<RectTransform>();
        textRect.anchorMin = Vector2.zero;
        textRect.anchorMax = Vector2.one;
        textRect.sizeDelta = Vector2.zero;
        
        TextMeshProUGUI tmp = textObj.AddComponent<TextMeshProUGUI>();
        tmp.text = text;
        tmp.fontSize = 32;
        tmp.alignment = TextAlignmentOptions.Center;
        tmp.color = Color.white;
        
        return buttonObj;
    }
    
    GameObject CreateText(string name, string text, Transform parent, Vector2 position, float fontSize)
    {
        GameObject textObj = new GameObject(name);
        textObj.transform.SetParent(parent);
        
        RectTransform rect = textObj.AddComponent<RectTransform>();
        rect.anchoredPosition = position;
        rect.sizeDelta = new Vector2(800, 100);
        
        TextMeshProUGUI tmp = textObj.AddComponent<TextMeshProUGUI>();
        tmp.text = text;
        tmp.fontSize = fontSize;
        tmp.alignment = TextAlignmentOptions.Center;
        tmp.color = Color.white;
        
        return textObj;
    }
}
```

### 실행 방법

1. Unity에서 GameObject 생성
2. `UICreator` 스크립트 추가
3. 재생하면 자동으로 전체 UI 생성됨
4. TextMeshPro가 설치되어 있어야 함 (Window > TextMeshPro > Import TMP Essential Resources)

### 조작법
- **ESC**: 일시정지 메뉴
- **H 키**: 체력 감소 테스트
- **S 키**: 점수 추가 테스트

---

## 정리

### 오늘 배운 내용
1. Canvas와 UI 렌더링 시스템
2. Text, Button, Image, Slider 활용
3. UI 이벤트 처리 (onClick, onValueChanged)
4. RectTransform을 통한 UI 배치
5. 완전한 게임 UI 시스템 구축

### 게임 개발에서의 활용
- **HUD**: 체력, 점수, 탄약 등 실시간 정보
- **메뉴**: 메인 메뉴, 설정, 일시정지
- **알림**: 레벨업, 퀘스트 완료 등

### UI 디자인 팁
- 일관된 색상 스킴 사용
- 충분한 여백 확보
- 폰트 크기는 최소 24 이상
- 중요한 정보는 화면 중앙 상단/하단

### 다음 시간 예고
Unity 애니메이션 시스템을 학습하여 캐릭터와 오브젝트에 동적인 움직임을 부여합니다.

