# 11일차: Unity 애니메이션과 Animator

## 학습 목표
- Animation Clip 이해
- Animator Controller 사용법
- State Machine과 트랜지션
- 스크립트에서 애니메이션 제어
- 캐릭터 애니메이션 시스템 구현

---

## 1. Unity 애니메이션 시스템

Unity는 두 가지 애니메이션 방식을 제공합니다.

### Animation vs Animator

```csharp
// Animation (레거시, 간단한 애니메이션)
Animation anim = GetComponent<Animation>();
anim.Play("Jump");

// Animator (현대적, 복잡한 애니메이션 시스템)
Animator animator = GetComponent<Animator>();
animator.SetTrigger("Jump");
```

---

## 2. Animator Controller

애니메이션의 상태와 전환을 관리하는 시스템입니다.

### Animator Controller 생성

```
Project 우클릭 > Create > Animator Controller
```

### 스크립트에서 Animator 제어

```csharp
Animator animator;

void Start()
{
    animator = GetComponent<Animator>();
}

void Update()
{
    // Trigger: 일회성 이벤트
    if (Input.GetKeyDown(KeyCode.Space))
    {
        animator.SetTrigger("Jump");
    }
    
    // Bool: 지속적인 상태
    if (Input.GetKey(KeyCode.W))
    {
        animator.SetBool("IsRunning", true);
    }
    else
    {
        animator.SetBool("IsRunning", false);
    }
    
    // Float: 연속적인 값
    float speed = Input.GetAxis("Vertical");
    animator.SetFloat("Speed", speed);
    
    // Integer
    int weaponType = 1;
    animator.SetInteger("WeaponType", weaponType);
}
```

---

## 3. Animation Parameters

Animator에서 사용하는 변수들입니다.

### Parameter 타입

```csharp
// Float - 속도, 방향 등
animator.SetFloat("MoveSpeed", 5.5f);
float currentSpeed = animator.GetFloat("MoveSpeed");

// Int - 무기 타입, 상태 번호 등
animator.SetInteger("WeaponID", 2);

// Bool - 상태 플래그
animator.SetBool("IsGrounded", true);
animator.SetBool("IsAttacking", false);

// Trigger - 일회성 액션
animator.SetTrigger("Attack");
animator.SetTrigger("TakeDamage");
animator.ResetTrigger("Attack");  // 트리거 취소
```

---

## 4. Animation State

각 애니메이션의 상태를 확인합니다.

```csharp
// 현재 애니메이션 상태 확인
AnimatorStateInfo stateInfo = animator.GetCurrentAnimatorStateInfo(0);  // 0 = Base Layer

// 특정 상태인지 확인 (State 이름의 해시값 사용)
if (stateInfo.IsName("Idle"))
{
    Debug.Log("대기 중");
}

// 애니메이션 재생 비율 (0.0 ~ 1.0)
float progress = stateInfo.normalizedTime;

// 전환 중인지 확인
if (animator.IsInTransition(0))
{
    Debug.Log("애니메이션 전환 중");
}
```

---

## 5. Animation Events

애니메이션의 특정 시점에 함수를 호출합니다.

### Animation Event 추가

```
Animation Clip 선택 > Animation 창 > Event 추가
```

### 이벤트 함수

```csharp
// Animation Event에서 호출되는 함수
public void OnFootstep()
{
    Debug.Log("발소리 재생");
    // 사운드 재생 코드
}

public void OnAttackHit()
{
    Debug.Log("공격 히트 판정");
    // 데미지 처리 코드
}

public void OnAnimationEnd()
{
    Debug.Log("애니메이션 종료");
}
```

---

## 6. Blend Tree

여러 애니메이션을 부드럽게 섞습니다.

```csharp
// Blend Tree Parameter 설정
animator.SetFloat("MoveSpeed", 0.5f);  // 걷기와 뛰기 사이

// 2D Blend Tree (X, Y 두 방향)
float horizontal = Input.GetAxis("Horizontal");
float vertical = Input.GetAxis("Vertical");

animator.SetFloat("VelocityX", horizontal);
animator.SetFloat("VelocityY", vertical);
```

---

## 7. Layer와 Avatar Mask

여러 애니메이션을 동시에 재생합니다.

```csharp
// Layer 가중치 조절
animator.SetLayerWeight(1, 0.8f);  // 1번 레이어를 80% 적용

// Layer 인덱스 가져오기
int upperBodyLayer = animator.GetLayerIndex("UpperBody");
animator.SetLayerWeight(upperBodyLayer, 1.0f);
```

---

## 실전 예시: 캐릭터 애니메이션 시스템

완전한 캐릭터 애니메이션 제어 시스템입니다.

```csharp
using UnityEngine;

// ========== 캐릭터 애니메이션 컨트롤러 ==========
public class CharacterAnimationController : MonoBehaviour
{
    [Header("컴포넌트")]
    public Animator animator;
    private Rigidbody rb;
    
    [Header("이동 설정")]
    public float walkSpeed = 2f;
    public float runSpeed = 5f;
    public float jumpForce = 7f;
    
    [Header("전투 설정")]
    public float attackCooldown = 1f;
    private float nextAttackTime = 0f;
    private int comboStep = 0;
    
    // 상태
    private bool isGrounded = true;
    private bool isAttacking = false;
    
    // Animation Parameter 해시 (성능 최적화)
    private int hashSpeed;
    private int hashIsGrounded;
    private int hashJump;
    private int hashAttack;
    private int hashComboStep;
    private int hashIsRunning;
    
    void Start()
    {
        // 컴포넌트 가져오기
        if (animator == null)
            animator = GetComponent<Animator>();
        
        rb = GetComponent<Rigidbody>();
        
        // 해시 값 캐싱 (문자열 비교보다 빠름)
        hashSpeed = Animator.StringToHash("Speed");
        hashIsGrounded = Animator.StringToHash("IsGrounded");
        hashJump = Animator.StringToHash("Jump");
        hashAttack = Animator.StringToHash("Attack");
        hashComboStep = Animator.StringToHash("ComboStep");
        hashIsRunning = Animator.StringToHash("IsRunning");
        
        Debug.Log("=== 캐릭터 애니메이션 시스템 ===");
        Debug.Log("WASD: 이동 | Shift: 달리기");
        Debug.Log("Space: 점프 | 좌클릭: 공격");
        Debug.Log("1: 승리 모션 | 2: 피격 모션\n");
    }
    
    void Update()
    {
        HandleMovement();
        HandleJump();
        HandleAttack();
        HandleSpecialActions();
        
        UpdateAnimator();
    }
    
    // ========== 이동 처리 ==========
    void HandleMovement()
    {
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");
        
        Vector3 movement = new Vector3(horizontal, 0, vertical);
        float moveSpeed = Input.GetKey(KeyCode.LeftShift) ? runSpeed : walkSpeed;
        
        if (movement.magnitude > 0)
        {
            // 이동
            transform.Translate(movement.normalized * moveSpeed * Time.deltaTime, Space.World);
            
            // 이동 방향으로 회전
            Quaternion targetRotation = Quaternion.LookRotation(movement);
            transform.rotation = Quaternion.Lerp(transform.rotation, targetRotation, Time.deltaTime * 10f);
        }
    }
    
    // ========== 점프 ==========
    void HandleJump()
    {
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            if (rb != null)
            {
                rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
            }
            
            animator.SetTrigger(hashJump);
            isGrounded = false;
        }
    }
    
    // ========== 공격 ==========
    void HandleAttack()
    {
        // 공격 중이거나 쿨다운 중이면 무시
        if (isAttacking || Time.time < nextAttackTime)
            return;
        
        if (Input.GetMouseButtonDown(0))
        {
            StartAttack();
        }
    }
    
    void StartAttack()
    {
        isAttacking = true;
        nextAttackTime = Time.time + attackCooldown;
        
        // 콤보 단계 증가
        comboStep++;
        if (comboStep > 3)
            comboStep = 1;
        
        animator.SetTrigger(hashAttack);
        animator.SetInteger(hashComboStep, comboStep);
        
        Debug.Log($"[공격] 콤보 {comboStep}단계");
        
        // 일정 시간 후 공격 상태 해제
        Invoke("EndAttack", 0.8f);
    }
    
    void EndAttack()
    {
        isAttacking = false;
        
        // 콤보 리셋 (시간 초과)
        Invoke("ResetCombo", 1f);
    }
    
    void ResetCombo()
    {
        if (!isAttacking)
        {
            comboStep = 0;
            animator.SetInteger(hashComboStep, 0);
        }
    }
    
    // ========== 특수 액션 ==========
    void HandleSpecialActions()
    {
        // 승리 모션
        if (Input.GetKeyDown(KeyCode.Alpha1))
        {
            animator.SetTrigger("Victory");
            Debug.Log("[승리 모션]");
        }
        
        // 피격 모션
        if (Input.GetKeyDown(KeyCode.Alpha2))
        {
            TakeDamage(20);
        }
        
        // 죽음 모션
        if (Input.GetKeyDown(KeyCode.Alpha3))
        {
            Die();
        }
    }
    
    public void TakeDamage(int damage)
    {
        animator.SetTrigger("TakeDamage");
        Debug.Log($"[피격!] {damage} 데미지");
    }
    
    void Die()
    {
        animator.SetTrigger("Die");
        Debug.Log("[사망]");
        
        // 입력 비활성화
        enabled = false;
    }
    
    // ========== Animator 업데이트 ==========
    void UpdateAnimator()
    {
        // 이동 속도 계산
        float speed = 0f;
        bool isRunning = false;
        
        if (Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.S) || 
            Input.GetKey(KeyCode.A) || Input.GetKey(KeyCode.D))
        {
            isRunning = Input.GetKey(KeyCode.LeftShift);
            speed = isRunning ? 1f : 0.5f;
        }
        
        // Animator Parameter 설정
        animator.SetFloat(hashSpeed, speed, 0.1f, Time.deltaTime);  // 부드러운 전환
        animator.SetBool(hashIsRunning, isRunning);
        animator.SetBool(hashIsGrounded, isGrounded);
    }
    
    // ========== 지면 체크 ==========
    void OnCollisionEnter(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = true;
        }
    }
    
    void OnCollisionStay(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = true;
        }
    }
    
    void OnCollisionExit(Collision collision)
    {
        if (collision.gameObject.CompareTag("Ground"))
        {
            isGrounded = false;
        }
    }
    
    // ========== Animation Events (Animation Clip에서 호출) ==========
    
    public void OnAttackStart()
    {
        Debug.Log("  → 공격 시작");
    }
    
    public void OnAttackHit()
    {
        Debug.Log("  → 공격 히트 판정!");
        
        // 앞쪽의 적에게 데미지
        Collider[] hits = Physics.OverlapSphere(transform.position + transform.forward * 1.5f, 1f);
        
        foreach (Collider hit in hits)
        {
            if (hit.CompareTag("Enemy"))
            {
                Debug.Log($"  → {hit.gameObject.name}에게 데미지!");
                // 적의 TakeDamage 호출
            }
        }
    }
    
    public void OnAttackEnd()
    {
        Debug.Log("  → 공격 종료");
    }
    
    public void OnFootstep()
    {
        // 발소리 재생 (사운드 시스템과 연동)
        Debug.Log("👣 발소리");
    }
    
    public void OnJumpStart()
    {
        Debug.Log("  → 점프!");
    }
    
    public void OnLand()
    {
        Debug.Log("  → 착지!");
    }
}

// ========== 간단한 코드 애니메이션 (Animator 없이) ==========
public class SimpleAnimator : MonoBehaviour
{
    [Header("회전 애니메이션")]
    public bool rotate = false;
    public float rotateSpeed = 100f;
    
    [Header("이동 애니메이션")]
    public bool bounce = false;
    public float bounceHeight = 1f;
    public float bounceSpeed = 2f;
    private Vector3 startPosition;
    
    [Header("크기 애니메이션")]
    public bool pulse = false;
    public float pulseScale = 1.5f;
    public float pulseSpeed = 2f;
    private Vector3 originalScale;
    
    void Start()
    {
        startPosition = transform.position;
        originalScale = transform.localScale;
    }
    
    void Update()
    {
        // 회전
        if (rotate)
        {
            transform.Rotate(Vector3.up * rotateSpeed * Time.deltaTime);
        }
        
        // 상하 이동
        if (bounce)
        {
            float newY = startPosition.y + Mathf.Sin(Time.time * bounceSpeed) * bounceHeight;
            transform.position = new Vector3(transform.position.x, newY, transform.position.z);
        }
        
        // 크기 변화
        if (pulse)
        {
            float scale = 1f + Mathf.Sin(Time.time * pulseSpeed) * (pulseScale - 1f);
            transform.localScale = originalScale * scale;
        }
    }
}

// ========== 이동 경로 애니메이션 ==========
public class PathAnimator : MonoBehaviour
{
    public Transform[] waypoints;
    public float moveSpeed = 5f;
    public bool loop = true;
    
    private int currentWaypointIndex = 0;
    
    void Update()
    {
        if (waypoints.Length == 0)
            return;
        
        // 현재 목표 지점
        Transform targetWaypoint = waypoints[currentWaypointIndex];
        
        // 이동
        transform.position = Vector3.MoveTowards(
            transform.position, 
            targetWaypoint.position, 
            moveSpeed * Time.deltaTime
        );
        
        // 목표에 도달
        if (Vector3.Distance(transform.position, targetWaypoint.position) < 0.1f)
        {
            currentWaypointIndex++;
            
            // 마지막 지점에 도달
            if (currentWaypointIndex >= waypoints.Length)
            {
                if (loop)
                {
                    currentWaypointIndex = 0;
                }
                else
                {
                    enabled = false;  // 애니메이션 정지
                }
            }
        }
    }
    
    // Scene 뷰에서 경로 표시
    void OnDrawGizmos()
    {
        if (waypoints == null || waypoints.Length < 2)
            return;
        
        Gizmos.color = Color.yellow;
        
        for (int i = 0; i < waypoints.Length - 1; i++)
        {
            if (waypoints[i] != null && waypoints[i + 1] != null)
            {
                Gizmos.DrawLine(waypoints[i].position, waypoints[i + 1].position);
            }
        }
        
        // 루프 연결선
        if (loop && waypoints[waypoints.Length - 1] != null && waypoints[0] != null)
        {
            Gizmos.DrawLine(waypoints[waypoints.Length - 1].position, waypoints[0].position);
        }
    }
}

// ========== 테스트용 애니메이터 설정 생성기 ==========
public class AnimatorSetupHelper : MonoBehaviour
{
    void Start()
    {
        Debug.Log("=== Animator 설정 가이드 ===");
        Debug.Log("\n1. Animator Controller 생성:");
        Debug.Log("   Project 우클릭 > Create > Animator Controller");
        Debug.Log("\n2. Parameters 추가:");
        Debug.Log("   - Float: Speed");
        Debug.Log("   - Bool: IsGrounded, IsRunning");
        Debug.Log("   - Trigger: Jump, Attack, TakeDamage, Die, Victory");
        Debug.Log("   - Int: ComboStep");
        Debug.Log("\n3. States 추가:");
        Debug.Log("   - Idle, Walk, Run, Jump, Attack1-3, TakeDamage, Die, Victory");
        Debug.Log("\n4. Transitions 설정:");
        Debug.Log("   - Idle ↔ Walk: Speed > 0.1 / Speed < 0.1");
        Debug.Log("   - Walk ↔ Run: IsRunning = true / false");
        Debug.Log("   - Any State → Jump: Jump trigger");
        Debug.Log("   - Any State → Attack: Attack trigger");
        Debug.Log("\n캐릭터에 Animator 컴포넌트와 CharacterAnimationController 스크립트를 추가하세요.\n");
    }
}
```

### 실행 방법

1. Unity에서 3D 캐릭터 모델 준비 (또는 Capsule 사용)
2. Animator Controller 생성 (가이드 참조)
3. 캐릭터에 `Animator` 컴포넌트 추가
4. `CharacterAnimationController` 스크립트 추가
5. Inspector에서 Animator Controller 연결
6. 재생 후 테스트

**참고**: 실제 애니메이션 Clip이 없으면 Parameter 값만 변경되고 시각적 변화는 없습니다. Mixamo 등에서 무료 애니메이션을 다운로드할 수 있습니다.

### 조작법
- **WASD**: 이동 (애니메이션: Idle → Walk)
- **Shift + WASD**: 달리기 (애니메이션: Walk → Run)
- **Space**: 점프 (애니메이션: Jump)
- **좌클릭**: 공격 (애니메이션: Attack 콤보)
- **1번 키**: 승리 모션
- **2번 키**: 피격 모션
- **3번 키**: 사망 모션

---

## 정리

### 오늘 배운 내용
1. Animator Controller와 State Machine
2. Animation Parameters (Float, Int, Bool, Trigger)
3. 스크립트에서 애니메이션 제어
4. Animation Events를 통한 타이밍 제어
5. 간단한 코드 애니메이션

### 게임 개발에서의 활용
- **캐릭터 애니메이션**: 이동, 점프, 공격, 피격
- **UI 애니메이션**: 메뉴 전환, 페이드 효과
- **오브젝트 애니메이션**: 문 열기, 상자 열기, 회전 아이템

### Animator 최적화 팁
- Parameter는 해시 값으로 캐싱 (StringToHash)
- 불필요한 Transition 제거
- Blend Tree 대신 단순 State 사용 (가능하면)
- Culling Mode 설정 (화면 밖에서는 애니메이션 중지)

### 무료 애니메이션 리소스
- **Mixamo**: 무료 캐릭터 + 애니메이션
- **Unity Asset Store**: 무료 애니메이션 팩

### 다음 시간 예고
Unity 사운드 시스템을 학습하여 게임에 효과음과 배경음악을 추가합니다.

