# 8일차: C# 기초 마무리와 Unity 핵심 개념

## 학습 목표
- 예외 처리(Exception Handling) 이해
- null 안전성과 null 체크
- Unity 핵심 개념 (GameObject, Component, Transform)
- 코루틴(Coroutine) 기초
- C# 기초 과정 총정리

---

## 1. 예외 처리(Exception Handling)

프로그램 실행 중 발생하는 오류를 처리하는 방법입니다.

### try-catch 문

```csharp
try
{
    // 오류가 발생할 수 있는 코드
    int[] numbers = { 1, 2, 3 };
    Debug.Log(numbers[10]);  // 인덱스 범위 초과 오류!
}
catch (System.Exception e)
{
    // 오류가 발생했을 때 실행되는 코드
    Debug.Log("오류 발생: " + e.Message);
}
```

### 특정 예외 처리

```csharp
try
{
    int result = 10 / 0;  // 0으로 나누기 오류
}
catch (System.DivideByZeroException e)
{
    Debug.Log("0으로 나눌 수 없습니다!");
}
catch (System.Exception e)
{
    Debug.Log("알 수 없는 오류: " + e.Message);
}
```

### finally 블록

```csharp
try
{
    // 코드 실행
}
catch (System.Exception e)
{
    Debug.Log("오류: " + e.Message);
}
finally
{
    // 오류 발생 여부와 관계없이 항상 실행
    Debug.Log("정리 작업 수행");
}
```

---

## 2. null 안전성

null은 "값이 없음"을 나타냅니다. null을 확인하지 않으면 **NullReferenceException** 오류가 발생합니다.

### null 체크

```csharp
string playerName = null;

// 안전하지 않은 코드
Debug.Log(playerName.Length);  // 오류 발생!

// 안전한 코드
if (playerName != null)
{
    Debug.Log(playerName.Length);
}
else
{
    Debug.Log("이름이 없습니다.");
}
```

### null 조건 연산자 (?.)

```csharp
string playerName = null;

// null이 아닐 때만 실행
int? length = playerName?.Length;  // null 반환 (오류 발생 안 함)

Debug.Log(length);  // 출력: (비어있음)
```

### null 병합 연산자 (??)

```csharp
string playerName = null;

// playerName이 null이면 "플레이어" 사용
string name = playerName ?? "플레이어";

Debug.Log(name);  // "플레이어"
```

---

## 3. Unity 핵심 개념

### GameObject

Unity에서 모든 것은 GameObject입니다.

```csharp
// GameObject 찾기
GameObject player = GameObject.Find("Player");

// 태그로 찾기
GameObject enemy = GameObject.FindGameObjectWithTag("Enemy");

// 모든 적 찾기
GameObject[] enemies = GameObject.FindGameObjectsWithTag("Enemy");

// GameObject 생성
GameObject newObject = new GameObject("MyObject");

// GameObject 삭제
Destroy(gameObject);  // 자신을 삭제
Destroy(enemy, 3f);   // 3초 후 삭제
```

### Component

GameObject에 기능을 추가하는 요소입니다.

```csharp
// 컴포넌트 가져오기
Rigidbody rb = GetComponent<Rigidbody>();

// 다른 GameObject의 컴포넌트 가져오기
Player playerScript = player.GetComponent<Player>();

// 컴포넌트 추가
Rigidbody newRb = gameObject.AddComponent<Rigidbody>();

// 컴포넌트 제거
Destroy(GetComponent<Rigidbody>());
```

### Transform

GameObject의 위치, 회전, 크기를 관리합니다.

```csharp
// 위치
transform.position = new Vector3(0, 5, 0);
transform.position += new Vector3(1, 0, 0);  // X축으로 1 이동

// 회전
transform.rotation = Quaternion.Euler(0, 90, 0);  // Y축 90도 회전
transform.Rotate(0, 45, 0);  // Y축으로 45도 더 회전

// 크기
transform.localScale = new Vector3(2, 2, 2);  // 2배 확대

// 부모-자식 관계
Transform parent = transform.parent;  // 부모 가져오기
Transform child = transform.GetChild(0);  // 첫 번째 자식 가져오기
```

---

## 4. Input 시스템

사용자 입력을 처리합니다.

```csharp
void Update()
{
    // 키 입력
    if (Input.GetKeyDown(KeyCode.Space))      // 스페이스 눌렀을 때
    {
        Debug.Log("점프!");
    }
    
    if (Input.GetKey(KeyCode.W))              // W키를 누르고 있을 때
    {
        transform.Translate(0, 0, 0.1f);      // 앞으로 이동
    }
    
    if (Input.GetKeyUp(KeyCode.F))            // F키를 뗐을 때
    {
        Debug.Log("상호작용 종료");
    }
    
    // 마우스 입력
    if (Input.GetMouseButtonDown(0))          // 좌클릭
    {
        Debug.Log("좌클릭!");
    }
    
    // 축 입력 (-1 ~ 1)
    float horizontal = Input.GetAxis("Horizontal");  // A/D, 좌/우 화살표
    float vertical = Input.GetAxis("Vertical");      // W/S, 상/하 화살표
    
    transform.Translate(horizontal * 0.1f, 0, vertical * 0.1f);
}
```

---

## 5. 코루틴(Coroutine)

시간을 두고 실행되는 함수입니다.

### 기본 코루틴

```csharp
using System.Collections;

// 코루틴 시작
StartCoroutine(MyCoroutine());

// 코루틴 정의
IEnumerator MyCoroutine()
{
    Debug.Log("시작!");
    
    // 3초 대기
    yield return new WaitForSeconds(3f);
    
    Debug.Log("3초 후!");
}
```

### 실용적인 코루틴 예시

```csharp
// 체력 회복 코루틴
IEnumerator RegenerateHealth()
{
    while (health < maxHealth)
    {
        health += 5;
        Debug.Log("체력 회복: " + health);
        
        yield return new WaitForSeconds(1f);  // 1초마다 회복
    }
    
    Debug.Log("체력 완전 회복!");
}

// 깜빡이는 효과
IEnumerator BlinkEffect(int count)
{
    for (int i = 0; i < count; i++)
    {
        GetComponent<Renderer>().enabled = false;  // 숨기기
        yield return new WaitForSeconds(0.2f);
        
        GetComponent<Renderer>().enabled = true;   // 보이기
        yield return new WaitForSeconds(0.2f);
    }
}

// 사용
StartCoroutine(RegenerateHealth());
StartCoroutine(BlinkEffect(5));  // 5번 깜빡임
```

---

## 6. Time 클래스

시간 관련 정보를 제공합니다.

```csharp
void Update()
{
    // 지난 프레임과의 시간 간격 (초)
    float deltaTime = Time.deltaTime;  // 약 0.016초 (60 FPS)
    
    // 프레임과 무관하게 일정한 속도로 이동
    transform.Translate(0, 0, 5f * Time.deltaTime);
    
    // 게임 시작 후 경과 시간
    float elapsedTime = Time.time;
    
    // 현재 프레임 레이트
    float fps = 1f / Time.deltaTime;
}
```

---

## 실전 예시: 종합 게임 시스템

지금까지 배운 모든 내용을 활용한 종합 예시입니다.

```csharp
using UnityEngine;
using System.Collections;
using System.Collections.Generic;

// ========== 플레이어 클래스 ==========
public class Player : MonoBehaviour
{
    // 스탯
    [Header("스탯")]
    public float maxHealth = 100f;
    public float currentHealth;
    public float moveSpeed = 5f;
    public float jumpForce = 5f;
    
    // 상태
    private bool isInvincible = false;
    private float invincibleDuration = 2f;
    
    // 아이템
    private Dictionary<string, int> inventory = new Dictionary<string, int>();
    
    void Start()
    {
        currentHealth = maxHealth;
        Debug.Log("=== 플레이어 초기화 완료 ===");
        Debug.Log($"체력: {currentHealth}/{maxHealth}");
        Debug.Log("\n조작법:");
        Debug.Log("WASD: 이동 | Space: 점프");
        Debug.Log("1~4: 스킬 | H: 체력 회복");
        Debug.Log("I: 인벤토리 | K: 데미지 받기 (테스트)\n");
    }
    
    void Update()
    {
        HandleMovement();
        HandleInput();
    }
    
    // ========== 이동 처리 ==========
    void HandleMovement()
    {
        // WASD 이동
        float horizontal = Input.GetAxis("Horizontal");  // A/D
        float vertical = Input.GetAxis("Vertical");      // W/S
        
        Vector3 movement = new Vector3(horizontal, 0, vertical);
        transform.Translate(movement * moveSpeed * Time.deltaTime);
        
        // 점프 (스페이스)
        if (Input.GetKeyDown(KeyCode.Space))
        {
            Jump();
        }
    }
    
    void Jump()
    {
        Debug.Log("점프!");
        // 실제로는 Rigidbody를 사용하지만 여기서는 간단히 표현
        transform.position += Vector3.up * 0.5f;
    }
    
    // ========== 입력 처리 ==========
    void HandleInput()
    {
        // 스킬
        if (Input.GetKeyDown(KeyCode.Alpha1))
        {
            UseSkill("화염 공격");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha2))
        {
            UseSkill("얼음 방패");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha3))
        {
            UseSkill("번개 질주");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha4))
        {
            StartCoroutine(ChargingSkill());
        }
        
        // 회복
        if (Input.GetKeyDown(KeyCode.H))
        {
            UsePotion();
        }
        
        // 인벤토리
        if (Input.GetKeyDown(KeyCode.I))
        {
            DisplayInventory();
        }
        
        // 데미지 테스트
        if (Input.GetKeyDown(KeyCode.K))
        {
            TakeDamage(20f);
        }
    }
    
    // ========== 스킬 사용 ==========
    void UseSkill(string skillName)
    {
        Debug.Log($"[스킬] {skillName} 발동!");
        
        if (skillName == "화염 공격")
        {
            Debug.Log("  → 적에게 화염 피해를 입힙니다!");
        }
        else if (skillName == "얼음 방패")
        {
            Debug.Log("  → 2초간 무적 상태!");
            StartCoroutine(ActivateInvincibility(2f));
        }
        else if (skillName == "번개 질주")
        {
            Debug.Log("  → 이동 속도 2배 증가!");
            StartCoroutine(SpeedBoost(3f));
        }
    }
    
    // 충전 스킬 (코루틴 활용)
    IEnumerator ChargingSkill()
    {
        Debug.Log("[충전 스킬] 충전 시작...");
        
        for (int i = 1; i <= 3; i++)
        {
            yield return new WaitForSeconds(1f);
            Debug.Log($"  충전 중... {i}/3");
        }
        
        Debug.Log("★★★ 충전 완료! 강력한 공격 발동! ★★★");
    }
    
    // ========== 무적 상태 ==========
    IEnumerator ActivateInvincibility(float duration)
    {
        isInvincible = true;
        Debug.Log("  [무적 ON]");
        
        yield return new WaitForSeconds(duration);
        
        isInvincible = false;
        Debug.Log("  [무적 OFF]");
    }
    
    // ========== 속도 증가 ==========
    IEnumerator SpeedBoost(float duration)
    {
        float originalSpeed = moveSpeed;
        moveSpeed *= 2f;
        
        Debug.Log($"  이동 속도: {originalSpeed} → {moveSpeed}");
        
        yield return new WaitForSeconds(duration);
        
        moveSpeed = originalSpeed;
        Debug.Log($"  이동 속도 원래대로: {moveSpeed}");
    }
    
    // ========== 데미지 받기 ==========
    public void TakeDamage(float damage)
    {
        if (isInvincible)
        {
            Debug.Log("[무적] 데미지 무시!");
            return;
        }
        
        currentHealth -= damage;
        
        if (currentHealth <= 0)
        {
            currentHealth = 0;
            Die();
        }
        else
        {
            Debug.Log($"[데미지] -{damage} HP (남은 체력: {currentHealth}/{maxHealth})");
            
            // 피격 시 무적 시간
            StartCoroutine(ActivateInvincibility(invincibleDuration));
        }
    }
    
    // ========== 사망 ==========
    void Die()
    {
        Debug.Log("========================================");
        Debug.Log("           플레이어 사망...");
        Debug.Log("========================================");
        Debug.Log("\n3초 후 부활합니다...\n");
        
        StartCoroutine(Respawn());
    }
    
    // ========== 부활 ==========
    IEnumerator Respawn()
    {
        // 3초 카운트다운
        for (int i = 3; i > 0; i--)
        {
            Debug.Log($"부활까지... {i}");
            yield return new WaitForSeconds(1f);
        }
        
        currentHealth = maxHealth;
        transform.position = Vector3.zero;  // 시작 위치로
        
        Debug.Log("★ 부활 완료! ★");
        Debug.Log($"체력: {currentHealth}/{maxHealth}\n");
    }
    
    // ========== 포션 사용 ==========
    void UsePotion()
    {
        if (currentHealth >= maxHealth)
        {
            Debug.Log("[회복 불가] 이미 체력이 가득합니다!");
            return;
        }
        
        // 인벤토리에서 포션 확인
        if (inventory.ContainsKey("체력 포션") && inventory["체력 포션"] > 0)
        {
            inventory["체력 포션"]--;
            
            float healAmount = 30f;
            currentHealth += healAmount;
            
            if (currentHealth > maxHealth)
                currentHealth = maxHealth;
            
            Debug.Log($"[포션 사용] +{healAmount} HP (현재: {currentHealth}/{maxHealth})");
            Debug.Log($"  남은 포션: {inventory["체력 포션"]}개");
        }
        else
        {
            // 포션이 없으면 자동으로 추가 (테스트용)
            Debug.Log("[포션 없음] 자동으로 포션 3개 획득!");
            
            if (!inventory.ContainsKey("체력 포션"))
                inventory.Add("체력 포션", 3);
            else
                inventory["체력 포션"] += 3;
        }
    }
    
    // ========== 인벤토리 표시 ==========
    void DisplayInventory()
    {
        Debug.Log("========================================");
        Debug.Log("            인벤토리");
        Debug.Log("========================================");
        
        if (inventory.Count == 0)
        {
            Debug.Log("아이템이 없습니다.");
        }
        else
        {
            foreach (var item in inventory)
            {
                Debug.Log($"• {item.Key}: {item.Value}개");
            }
        }
        
        Debug.Log("========================================");
    }
    
    // ========== 아이템 획득 ==========
    public void AddItem(string itemName, int quantity)
    {
        if (inventory.ContainsKey(itemName))
        {
            inventory[itemName] += quantity;
        }
        else
        {
            inventory.Add(itemName, quantity);
        }
        
        Debug.Log($"[아이템 획득] {itemName} x{quantity}");
    }
}

// ========== 적 클래스 ==========
public class Enemy : MonoBehaviour
{
    public string enemyName = "고블린";
    public float health = 50f;
    public float damage = 15f;
    public float detectionRange = 10f;
    
    private Transform player;
    private bool isAlive = true;
    
    void Start()
    {
        // 플레이어 찾기
        GameObject playerObject = GameObject.FindGameObjectWithTag("Player");
        
        if (playerObject != null)
        {
            player = playerObject.transform;
        }
        
        Debug.Log($"[{enemyName}] 생성됨 (체력: {health})");
    }
    
    void Update()
    {
        if (!isAlive || player == null)
            return;
        
        // 플레이어와의 거리 계산
        float distance = Vector3.Distance(transform.position, player.position);
        
        // 감지 범위 내에 있으면 추적
        if (distance <= detectionRange)
        {
            ChasePlayer();
        }
    }
    
    void ChasePlayer()
    {
        // 플레이어 방향으로 이동
        Vector3 direction = (player.position - transform.position).normalized;
        transform.position += direction * 2f * Time.deltaTime;
        
        // 플레이어를 바라봄
        transform.LookAt(player);
    }
    
    public void TakeDamage(float damage)
    {
        if (!isAlive)
            return;
        
        health -= damage;
        
        Debug.Log($"[{enemyName}] {damage} 데미지 받음 (남은 체력: {health})");
        
        if (health <= 0)
        {
            Die();
        }
    }
    
    void Die()
    {
        isAlive = false;
        Debug.Log($"★ [{enemyName}] 처치됨! ★");
        
        // 보상 지급
        GameObject playerObject = GameObject.FindGameObjectWithTag("Player");
        if (playerObject != null)
        {
            Player playerScript = playerObject.GetComponent<Player>();
            if (playerScript != null)
            {
                playerScript.AddItem("골드", Random.Range(10, 30));
                
                // 낮은 확률로 포션 드롭
                if (Random.Range(0f, 100f) < 30f)
                {
                    playerScript.AddItem("체력 포션", 1);
                }
            }
        }
        
        // 오브젝트 삭제
        Destroy(gameObject, 1f);
    }
}

// ========== 게임 매니저 ==========
public class ComprehensiveGameSystem : MonoBehaviour
{
    void Start()
    {
        Debug.Log("========================================");
        Debug.Log("        C# 기초 종합 시스템");
        Debug.Log("========================================");
        Debug.Log("Player 태그가 지정된 GameObject를 생성하고");
        Debug.Log("Player 스크립트를 추가하세요.\n");
    }
}
```

### 실행 방법

1. Unity에서 GameObject 생성 (Hierarchy 우클릭 > Create Empty)
2. GameObject 이름을 "Player"로 변경
3. GameObject의 Tag를 "Player"로 설정 (Inspector 상단)
4. `Player` 스크립트를 Player GameObject에 추가
5. 빈 GameObject를 만들어 `ComprehensiveGameSystem` 스크립트 추가
6. 재생 후 테스트

### 조작법
- **WASD**: 이동
- **Space**: 점프
- **1번 키**: 화염 공격
- **2번 키**: 얼음 방패 (2초 무적)
- **3번 키**: 번개 질주 (3초간 속도 2배)
- **4번 키**: 충전 스킬 (3초 충전)
- **H 키**: 체력 포션 사용
- **I 키**: 인벤토리 보기
- **K 키**: 데미지 받기 테스트 (20 데미지)

---

## C# 기초 과정 총정리

### 1~8일차 요약

#### 1일차: C# 기초와 변수
- 데이터 타입 (int, float, string, bool)
- 변수 선언 및 초기화
- Unity 스크립트 구조

#### 2일차: 조건문과 게임 로직
- if, else if, else
- 비교 연산자, 논리 연산자
- switch 문

#### 3일차: 반복문과 배열
- for, while, foreach
- 배열 선언 및 사용
- break, continue

#### 4일차: 함수와 메서드
- 함수 정의 및 호출
- 매개변수와 반환값
- 함수 오버로딩

#### 5일차: 클래스와 객체
- 객체지향 프로그래밍
- 클래스 정의
- 생성자, 프로퍼티

#### 6일차: 상속과 다형성
- 상속 (부모-자식)
- virtual, override
- abstract 클래스

#### 7일차: 컬렉션과 제네릭
- List<T>
- Dictionary<TKey, TValue>
- 제네릭 개념

#### 8일차: Unity 핵심 + 마무리
- 예외 처리
- null 안전성
- GameObject, Component, Transform
- 코루틴

---

## 다음 단계 (9~15일차 예고)

### 응용 과정에서 배울 내용
- **Unity Physics**: 물리 엔진 활용
- **UI 시스템**: 게임 UI 제작
- **애니메이션**: 캐릭터 애니메이션
- **사운드**: 오디오 시스템
- **세이브/로드**: 데이터 저장
- **AI**: 적 인공지능
- **최종 프로젝트**: 간단한 게임 완성

---

## 정리

### 오늘 배운 내용
1. try-catch를 통한 예외 처리
2. null 체크와 안전한 코드 작성
3. Unity GameObject와 Component
4. Input 시스템
5. Coroutine을 통한 시간 기반 동작
6. C# 기초 과정 총정리

### 게임 개발 핵심 포인트
- **예외 처리**: 예상치 못한 오류 대비
- **null 체크**: NullReferenceException 방지
- **코루틴**: 타이머, 애니메이션, 대기 처리
- **컴포넌트**: Unity의 모듈화 시스템

### 축하합니다!
C# 기초 과정을 완료했습니다! 이제 게임 개발에 필요한 기본 문법과 개념을 모두 이해했습니다. 9일차부터는 Unity의 실전 기능들을 학습하며 실제 게임을 만들어봅니다.

