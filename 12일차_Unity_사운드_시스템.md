# 12일차: Unity 사운드 시스템

## 학습 목표
- AudioSource와 AudioClip 이해
- 효과음과 배경음악 재생
- 3D 사운드와 공간 음향
- 사운드 믹싱과 볼륨 조절
- 게임 사운드 매니저 구현

---

## 1. Unity 오디오 시스템

Unity의 오디오 시스템은 2D/3D 사운드를 모두 지원합니다.

### 핵심 컴포넌트
- **AudioClip**: 오디오 파일 (mp3, wav, ogg 등)
- **AudioSource**: 사운드를 재생하는 컴포넌트
- **AudioListener**: 사운드를 듣는 컴포넌트 (보통 카메라에 부착)

---

## 2. AudioSource 기본 사용법

### 사운드 재생

```csharp
using UnityEngine;

public class SoundPlayer : MonoBehaviour
{
    public AudioClip soundClip;
    private AudioSource audioSource;
    
    void Start()
    {
        audioSource = GetComponent<AudioSource>();
        
        // AudioSource가 없으면 추가
        if (audioSource == null)
        {
            audioSource = gameObject.AddComponent<AudioSource>();
        }
    }
    
    void Update()
    {
        // 스페이스바로 사운드 재생
        if (Input.GetKeyDown(KeyCode.Space))
        {
            PlaySound();
        }
    }
    
    void PlaySound()
    {
        // 방법 1: AudioSource에 할당된 clip 재생
        audioSource.Play();
        
        // 방법 2: 특정 clip 재생
        audioSource.PlayOneShot(soundClip);
        
        // 방법 3: 간단한 2D 사운드 재생 (새 AudioSource 생성)
        AudioSource.PlayClipAtPoint(soundClip, transform.position);
    }
}
```

### AudioSource 속성

```csharp
AudioSource audio = GetComponent<AudioSource>();

// 볼륨 (0.0 ~ 1.0)
audio.volume = 0.5f;

// 피치 (음높이, 0.0 ~ 3.0, 기본 1.0)
audio.pitch = 1.2f;

// 루프 (반복 재생)
audio.loop = true;

// 재생 시작 시 자동 재생
audio.playOnAwake = true;

// 음소거
audio.mute = false;
```

---

## 3. 사운드 제어

### 재생 제어

```csharp
AudioSource audio = GetComponent<AudioSource>();

// 재생
audio.Play();

// 일시정지
audio.Pause();

// 계속 재생
audio.UnPause();

// 정지 (처음부터 다시 재생됨)
audio.Stop();

// 재생 중인지 확인
if (audio.isPlaying)
{
    Debug.Log("재생 중");
}

// 재생 시간 조절
audio.time = 5.0f;  // 5초 지점으로 이동
```

### 페이드 인/아웃

```csharp
using System.Collections;

public class AudioFader : MonoBehaviour
{
    public AudioSource audioSource;
    
    // 페이드 인
    public IEnumerator FadeIn(float duration)
    {
        audioSource.volume = 0f;
        audioSource.Play();
        
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            audioSource.volume = Mathf.Lerp(0f, 1f, elapsed / duration);
            yield return null;
        }
        
        audioSource.volume = 1f;
    }
    
    // 페이드 아웃
    public IEnumerator FadeOut(float duration)
    {
        float startVolume = audioSource.volume;
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            audioSource.volume = Mathf.Lerp(startVolume, 0f, elapsed / duration);
            yield return null;
        }
        
        audioSource.volume = 0f;
        audioSource.Stop();
    }
}
```

---

## 4. 3D 사운드

공간감이 있는 3D 사운드를 구현합니다.

### 3D 사운드 설정

```csharp
AudioSource audio = GetComponent<AudioSource>();

// 3D 사운드로 설정
audio.spatialBlend = 1.0f;  // 0 = 2D, 1 = 3D

// 최소 거리 (이 거리까지는 최대 볼륨)
audio.minDistance = 1f;

// 최대 거리 (이 거리부터는 들리지 않음)
audio.maxDistance = 50f;

// 감쇠 방식
audio.rolloffMode = AudioRolloffMode.Logarithmic;  // 자연스러운 감소

// 도플러 효과 (움직이는 소리의 음높이 변화)
audio.dopplerLevel = 1.0f;
```

---

## 5. 사운드 믹싱

여러 사운드의 밸런스를 조절합니다.

```csharp
public class AudioMixer : MonoBehaviour
{
    [Header("볼륨 설정")]
    [Range(0f, 1f)]
    public float masterVolume = 1f;
    
    [Range(0f, 1f)]
    public float bgmVolume = 0.7f;
    
    [Range(0f, 1f)]
    public float sfxVolume = 1f;
    
    public AudioSource bgmSource;
    public AudioSource[] sfxSources;
    
    void Update()
    {
        // BGM 볼륨 조절
        if (bgmSource != null)
        {
            bgmSource.volume = masterVolume * bgmVolume;
        }
        
        // 효과음 볼륨 조절
        foreach (AudioSource sfx in sfxSources)
        {
            if (sfx != null)
            {
                sfx.volume = masterVolume * sfxVolume;
            }
        }
    }
}
```

---

## 실전 예시: 게임 사운드 매니저

완전한 사운드 시스템을 관리하는 매니저입니다.

```csharp
using UnityEngine;
using System.Collections;
using System.Collections.Generic;

// ========== 사운드 타입 ==========
public enum SoundType
{
    BGM,        // 배경음악
    SFX,        // 효과음
    UI,         // UI 사운드
    Voice       // 보이스
}

// ========== 사운드 데이터 ==========
[System.Serializable]
public class SoundData
{
    public string soundName;
    public AudioClip clip;
    public SoundType type;
    [Range(0f, 1f)]
    public float volume = 1f;
    public bool loop = false;
}

// ========== 사운드 매니저 (싱글톤) ==========
public class SoundManager : MonoBehaviour
{
    public static SoundManager Instance { get; private set; }
    
    [Header("사운드 데이터")]
    public List<SoundData> sounds = new List<SoundData>();
    
    [Header("볼륨 설정")]
    [Range(0f, 1f)] public float masterVolume = 1f;
    [Range(0f, 1f)] public float bgmVolume = 0.7f;
    [Range(0f, 1f)] public float sfxVolume = 1f;
    [Range(0f, 1f)] public float uiVolume = 1f;
    [Range(0f, 1f)] public float voiceVolume = 1f;
    
    // AudioSource 풀
    private Dictionary<string, AudioSource> bgmSources = new Dictionary<string, AudioSource>();
    private List<AudioSource> sfxPool = new List<AudioSource>();
    private int poolSize = 10;
    
    // 현재 재생 중인 BGM
    private AudioSource currentBGM;
    private string currentBGMName;
    
    void Awake()
    {
        // 싱글톤 패턴
        if (Instance == null)
        {
            Instance = this;
            DontDestroyOnLoad(gameObject);
            Initialize();
        }
        else
        {
            Destroy(gameObject);
        }
    }
    
    void Initialize()
    {
        // AudioSource 풀 생성
        for (int i = 0; i < poolSize; i++)
        {
            AudioSource source = gameObject.AddComponent<AudioSource>();
            source.playOnAwake = false;
            sfxPool.Add(source);
        }
        
        // 볼륨 로드
        LoadVolumes();
        
        Debug.Log("=== 사운드 매니저 초기화 완료 ===");
        Debug.Log($"등록된 사운드: {sounds.Count}개");
        Debug.Log($"SFX 풀 크기: {poolSize}\n");
    }
    
    // ========== BGM 재생 ==========
    public void PlayBGM(string soundName, bool fadeIn = false, float fadeDuration = 1f)
    {
        SoundData data = FindSound(soundName);
        if (data == null || data.type != SoundType.BGM)
        {
            Debug.LogWarning($"BGM을 찾을 수 없습니다: {soundName}");
            return;
        }
        
        // 이미 재생 중이면 무시
        if (currentBGMName == soundName && currentBGM != null && currentBGM.isPlaying)
        {
            return;
        }
        
        // 이전 BGM 정지
        if (currentBGM != null)
        {
            if (fadeIn)
            {
                StartCoroutine(CrossfadeBGM(data, fadeDuration));
                return;
            }
            else
            {
                currentBGM.Stop();
            }
        }
        
        // BGM AudioSource 가져오기 또는 생성
        if (!bgmSources.ContainsKey(soundName))
        {
            AudioSource source = gameObject.AddComponent<AudioSource>();
            source.clip = data.clip;
            source.loop = true;
            source.playOnAwake = false;
            bgmSources.Add(soundName, source);
        }
        
        currentBGM = bgmSources[soundName];
        currentBGMName = soundName;
        
        // 볼륨 설정 및 재생
        currentBGM.volume = masterVolume * bgmVolume * data.volume;
        
        if (fadeIn)
        {
            StartCoroutine(FadeInBGM(fadeDuration));
        }
        else
        {
            currentBGM.Play();
        }
        
        Debug.Log($"[BGM 재생] {soundName}");
    }
    
    IEnumerator FadeInBGM(float duration)
    {
        currentBGM.volume = 0f;
        currentBGM.Play();
        
        float targetVolume = masterVolume * bgmVolume;
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            currentBGM.volume = Mathf.Lerp(0f, targetVolume, elapsed / duration);
            yield return null;
        }
        
        currentBGM.volume = targetVolume;
    }
    
    IEnumerator CrossfadeBGM(SoundData newData, float duration)
    {
        AudioSource oldBGM = currentBGM;
        float oldVolume = oldBGM.volume;
        
        // 새 BGM 준비
        if (!bgmSources.ContainsKey(newData.soundName))
        {
            AudioSource source = gameObject.AddComponent<AudioSource>();
            source.clip = newData.clip;
            source.loop = true;
            bgmSources.Add(newData.soundName, source);
        }
        
        currentBGM = bgmSources[newData.soundName];
        currentBGMName = newData.soundName;
        currentBGM.volume = 0f;
        currentBGM.Play();
        
        float targetVolume = masterVolume * bgmVolume * newData.volume;
        float elapsed = 0f;
        
        // 크로스페이드
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            float t = elapsed / duration;
            
            oldBGM.volume = Mathf.Lerp(oldVolume, 0f, t);
            currentBGM.volume = Mathf.Lerp(0f, targetVolume, t);
            
            yield return null;
        }
        
        oldBGM.Stop();
        currentBGM.volume = targetVolume;
    }
    
    public void StopBGM(bool fadeOut = false, float fadeDuration = 1f)
    {
        if (currentBGM == null)
            return;
        
        if (fadeOut)
        {
            StartCoroutine(FadeOutBGM(fadeDuration));
        }
        else
        {
            currentBGM.Stop();
        }
    }
    
    IEnumerator FadeOutBGM(float duration)
    {
        float startVolume = currentBGM.volume;
        float elapsed = 0f;
        
        while (elapsed < duration)
        {
            elapsed += Time.deltaTime;
            currentBGM.volume = Mathf.Lerp(startVolume, 0f, elapsed / duration);
            yield return null;
        }
        
        currentBGM.Stop();
    }
    
    // ========== 효과음 재생 ==========
    public void PlaySFX(string soundName)
    {
        SoundData data = FindSound(soundName);
        if (data == null || data.type != SoundType.SFX)
        {
            Debug.LogWarning($"효과음을 찾을 수 없습니다: {soundName}");
            return;
        }
        
        // 사용 가능한 AudioSource 찾기
        AudioSource source = GetAvailableSFXSource();
        
        if (source != null)
        {
            source.clip = data.clip;
            source.volume = masterVolume * sfxVolume * data.volume;
            source.loop = false;
            source.PlayOneShot(data.clip);
        }
    }
    
    public void PlaySFX3D(string soundName, Vector3 position)
    {
        SoundData data = FindSound(soundName);
        if (data == null)
        {
            Debug.LogWarning($"효과음을 찾을 수 없습니다: {soundName}");
            return;
        }
        
        // 3D 공간에서 사운드 재생
        AudioSource.PlayClipAtPoint(data.clip, position, masterVolume * sfxVolume * data.volume);
    }
    
    AudioSource GetAvailableSFXSource()
    {
        // 재생 중이지 않은 Source 찾기
        foreach (AudioSource source in sfxPool)
        {
            if (!source.isPlaying)
            {
                return source;
            }
        }
        
        // 모두 사용 중이면 새로 생성
        AudioSource newSource = gameObject.AddComponent<AudioSource>();
        newSource.playOnAwake = false;
        sfxPool.Add(newSource);
        
        Debug.LogWarning("SFX 풀이 부족하여 새 AudioSource 생성");
        
        return newSource;
    }
    
    // ========== UI 사운드 ==========
    public void PlayUI(string soundName)
    {
        SoundData data = FindSound(soundName);
        if (data == null || data.type != SoundType.UI)
        {
            Debug.LogWarning($"UI 사운드를 찾을 수 없습니다: {soundName}");
            return;
        }
        
        AudioSource source = GetAvailableSFXSource();
        if (source != null)
        {
            source.clip = data.clip;
            source.volume = masterVolume * uiVolume * data.volume;
            source.PlayOneShot(data.clip);
        }
    }
    
    // ========== 볼륨 조절 ==========
    public void SetMasterVolume(float volume)
    {
        masterVolume = Mathf.Clamp01(volume);
        UpdateAllVolumes();
        SaveVolumes();
    }
    
    public void SetBGMVolume(float volume)
    {
        bgmVolume = Mathf.Clamp01(volume);
        if (currentBGM != null)
        {
            currentBGM.volume = masterVolume * bgmVolume;
        }
        SaveVolumes();
    }
    
    public void SetSFXVolume(float volume)
    {
        sfxVolume = Mathf.Clamp01(volume);
        SaveVolumes();
    }
    
    void UpdateAllVolumes()
    {
        if (currentBGM != null)
        {
            currentBGM.volume = masterVolume * bgmVolume;
        }
    }
    
    // ========== 볼륨 저장/로드 ==========
    void SaveVolumes()
    {
        PlayerPrefs.SetFloat("MasterVolume", masterVolume);
        PlayerPrefs.SetFloat("BGMVolume", bgmVolume);
        PlayerPrefs.SetFloat("SFXVolume", sfxVolume);
        PlayerPrefs.SetFloat("UIVolume", uiVolume);
        PlayerPrefs.Save();
    }
    
    void LoadVolumes()
    {
        masterVolume = PlayerPrefs.GetFloat("MasterVolume", 1f);
        bgmVolume = PlayerPrefs.GetFloat("BGMVolume", 0.7f);
        sfxVolume = PlayerPrefs.GetFloat("SFXVolume", 1f);
        uiVolume = PlayerPrefs.GetFloat("UIVolume", 1f);
    }
    
    // ========== 유틸리티 ==========
    SoundData FindSound(string soundName)
    {
        return sounds.Find(s => s.soundName == soundName);
    }
    
    public void StopAllSFX()
    {
        foreach (AudioSource source in sfxPool)
        {
            source.Stop();
        }
    }
}

// ========== 테스트용 사운드 플레이어 ==========
public class SoundTester : MonoBehaviour
{
    void Start()
    {
        Debug.Log("=== 사운드 시스템 테스트 ===");
        Debug.Log("1: BGM 재생 | 2: BGM 정지");
        Debug.Log("3: 효과음 재생 | 4: UI 사운드");
        Debug.Log("+/-: 볼륨 조절\n");
    }
    
    void Update()
    {
        if (SoundManager.Instance == null)
            return;
        
        // BGM 테스트
        if (Input.GetKeyDown(KeyCode.Alpha1))
        {
            SoundManager.Instance.PlayBGM("MainTheme", true, 2f);
        }
        
        if (Input.GetKeyDown(KeyCode.Alpha2))
        {
            SoundManager.Instance.StopBGM(true, 1f);
        }
        
        // 효과음 테스트
        if (Input.GetKeyDown(KeyCode.Alpha3))
        {
            SoundManager.Instance.PlaySFX("Explosion");
        }
        
        // UI 사운드 테스트
        if (Input.GetKeyDown(KeyCode.Alpha4))
        {
            SoundManager.Instance.PlayUI("ButtonClick");
        }
        
        // 볼륨 조절
        if (Input.GetKeyDown(KeyCode.Plus) || Input.GetKeyDown(KeyCode.KeypadPlus))
        {
            float newVolume = SoundManager.Instance.masterVolume + 0.1f;
            SoundManager.Instance.SetMasterVolume(newVolume);
            Debug.Log($"마스터 볼륨: {newVolume:F1}");
        }
        
        if (Input.GetKeyDown(KeyCode.Minus) || Input.GetKeyDown(KeyCode.KeypadMinus))
        {
            float newVolume = SoundManager.Instance.masterVolume - 0.1f;
            SoundManager.Instance.SetMasterVolume(newVolume);
            Debug.Log($"마스터 볼륨: {newVolume:F1}");
        }
    }
}
```

### 실행 방법

1. Unity에서 빈 GameObject 생성, 이름을 "SoundManager"로 변경
2. `SoundManager` 스크립트 추가
3. Inspector의 Sounds 리스트에 오디오 파일 추가
   - Sound Name: "MainTheme", Clip: (BGM 파일), Type: BGM
   - Sound Name: "Explosion", Clip: (효과음 파일), Type: SFX
   - Sound Name: "ButtonClick", Clip: (UI 사운드 파일), Type: UI
4. 다른 GameObject에 `SoundTester` 스크립트 추가
5. 재생 후 테스트

### 조작법
- **1번 키**: BGM 재생 (페이드 인)
- **2번 키**: BGM 정지 (페이드 아웃)
- **3번 키**: 효과음 재생
- **4번 키**: UI 사운드 재생
- **+/-**: 마스터 볼륨 조절

---

## 정리

### 오늘 배운 내용
1. AudioSource와 AudioClip 기본 사용법
2. 2D/3D 사운드 재생
3. 페이드 인/아웃 효과
4. 사운드 믹싱과 볼륨 관리
5. 싱글톤 사운드 매니저 구현

### 게임 개발에서의 활용
- **BGM**: 메인 테마, 전투 음악, 환경 음악
- **SFX**: 공격, 점프, 아이템 획득
- **UI**: 버튼 클릭, 창 열기/닫기
- **3D 사운드**: 발소리, 환경음, 적 소리

### 사운드 최적화 팁
- 배경음악은 압축 형식 (OGG) 사용
- 짧은 효과음은 비압축 (WAV) 사용
- AudioSource 풀링으로 성능 향상
- 불필요한 3D 계산 피하기 (UI는 2D)

### 무료 사운드 리소스
- **Freesound.org**: 효과음
- **Incompetech**: 무료 BGM
- **Unity Asset Store**: 무료 사운드 팩

### 다음 시간 예고
데이터 저장과 로드 시스템을 학습하여 게임 진행 상황을 저장하고 불러오는 방법을 배웁니다.

