# 9일차: Unity Physics와 충돌 처리

## 학습 목표
- Rigidbody와 물리 엔진 이해
- Collider의 종류와 활용
- 충돌 감지 (OnCollisionEnter, OnTriggerEnter)
- 물리 기반 이동과 점프 구현
- 실전 슈팅 게임 메커니즘

---

## 1. Unity Physics 시스템

Unity는 강력한 물리 엔진을 내장하고 있어 중력, 충돌, 힘 등을 자동으로 처리합니다.

### 핵심 컴포넌트
- **Rigidbody**: 물리 법칙을 적용받는 오브젝트
- **Collider**: 충돌 영역 정의

---

## 2. Rigidbody

GameObject에 물리 속성을 부여합니다.

### 주요 속성

```csharp
Rigidbody rb;

void Start()
{
    rb = GetComponent<Rigidbody>();
    
    // 질량
    rb.mass = 10f;
    
    // 중력 사용 여부
    rb.useGravity = true;
    
    // 회전 잠금 (X, Y, Z축)
    rb.constraints = RigidbodyConstraints.FreezeRotation;
}
```

### 힘 가하기

```csharp
void Update()
{
    if (Input.GetKeyDown(KeyCode.Space))
    {
        // 순간적인 힘 (점프)
        rb.AddForce(Vector3.up * 5f, ForceMode.Impulse);
    }
    
    // 지속적인 힘 (가속)
    if (Input.GetKey(KeyCode.W))
    {
        rb.AddForce(Vector3.forward * 10f);
    }
}

// 속도 직접 설정
void Jump()
{
    rb.velocity = new Vector3(rb.velocity.x, 10f, rb.velocity.z);
}
```

### ForceMode 종류

```csharp
// Force: 지속적인 힘 (질량 고려)
rb.AddForce(Vector3.forward * 10f, ForceMode.Force);

// Impulse: 순간적인 힘 (질량 고려) - 점프, 폭발
rb.AddForce(Vector3.up * 5f, ForceMode.Impulse);

// Acceleration: 지속적인 힘 (질량 무시)
rb.AddForce(Vector3.forward * 10f, ForceMode.Acceleration);

// VelocityChange: 순간적인 힘 (질량 무시)
rb.AddForce(Vector3.right * 5f, ForceMode.VelocityChange);
```

---

## 3. Collider

충돌 영역을 정의합니다.

### Collider 종류

```csharp
// Box Collider: 박스 모양
BoxCollider boxCol = gameObject.AddComponent<BoxCollider>();
boxCol.size = new Vector3(1, 2, 1);

// Sphere Collider: 구 모양
SphereCollider sphereCol = gameObject.AddComponent<SphereCollider>();
sphereCol.radius = 0.5f;

// Capsule Collider: 캡슐 모양 (캐릭터에 적합)
CapsuleCollider capsuleCol = gameObject.AddComponent<CapsuleCollider>();
capsuleCol.height = 2f;
capsuleCol.radius = 0.5f;

// Mesh Collider: 복잡한 메시 모양
MeshCollider meshCol = gameObject.AddComponent<MeshCollider>();
meshCol.convex = true;  // Rigidbody와 함께 사용 시 필요
```

### Trigger vs Collider

```csharp
// Trigger: 통과 가능 (감지만)
GetComponent<BoxCollider>().isTrigger = true;

// Collider: 물리적 충돌
GetComponent<BoxCollider>().isTrigger = false;
```

---

## 4. 충돌 감지

### OnCollisionEnter (물리적 충돌)

```csharp
void OnCollisionEnter(Collision collision)
{
    // 충돌한 오브젝트
    Debug.Log("충돌: " + collision.gameObject.name);
    
    // 태그 확인
    if (collision.gameObject.CompareTag("Enemy"))
    {
        Debug.Log("적과 충돌!");
    }
    
    // 충돌 지점
    ContactPoint contact = collision.contacts[0];
    Debug.Log("충돌 위치: " + contact.point);
}

// 충돌 중
void OnCollisionStay(Collision collision)
{
    Debug.Log("충돌 중...");
}

// 충돌 종료
void OnCollisionExit(Collision collision)
{
    Debug.Log("충돌 종료");
}
```

### OnTriggerEnter (트리거 영역)

```csharp
void OnTriggerEnter(Collider other)
{
    Debug.Log("트리거 진입: " + other.gameObject.name);
    
    // 아이템 획득
    if (other.CompareTag("Item"))
    {
        Debug.Log("아이템 획득!");
        Destroy(other.gameObject);
    }
}

void OnTriggerStay(Collider other)
{
    Debug.Log("트리거 영역 안에 있음");
}

void OnTriggerExit(Collider other)
{
    Debug.Log("트리거 영역 벗어남");
}
```

---

## 5. 레이캐스트 (Raycast)

보이지 않는 광선을 쏴서 물체를 감지합니다.

### 기본 레이캐스트

```csharp
void Update()
{
    // 앞으로 광선 발사
    Ray ray = new Ray(transform.position, transform.forward);
    RaycastHit hit;
    
    if (Physics.Raycast(ray, out hit, 10f))  // 10미터 거리
    {
        Debug.Log("감지: " + hit.collider.gameObject.name);
        Debug.Log("거리: " + hit.distance);
    }
    
    // 간단한 방법
    if (Physics.Raycast(transform.position, transform.forward, out hit, 10f))
    {
        // 적 감지
        if (hit.collider.CompareTag("Enemy"))
        {
            Debug.Log("적 발견!");
        }
    }
}
```

### 시각적 디버그

```csharp
void Update()
{
    // Scene 뷰에서 레이 표시 (게임 화면에는 안 보임)
    Debug.DrawRay(transform.position, transform.forward * 10f, Color.red);
}
```

---

## 실전 예시: 3D 슈팅 게임

물리와 충돌을 활용한 3D 슈팅 게임입니다.

```csharp
using UnityEngine;
using System.Collections;
using System.Collections.Generic;

// ========== 플레이어 컨트롤러 ==========
public class PlayerController : MonoBehaviour
{
    [Header("이동 설정")]
    public float moveSpeed = 5f;
    public float jumpForce = 8f;
    public float mouseSensitivity = 2f;
    
    [Header("슈팅 설정")]
    public GameObject bulletPrefab;
    public Transform firePoint;
    public float bulletSpeed = 20f;
    public float fireRate = 0.2f;
    
    [Header("체력")]
    public int maxHealth = 100;
    private int currentHealth;
    
    // 컴포넌트
    private Rigidbody rb;
    private Camera playerCamera;
    
    // 상태
    private bool isGrounded;
    private float nextFireTime;
    private float cameraRotationX;
    
    void Start()
    {
        rb = GetComponent<Rigidbody>();
        
        // 카메라 찾기 또는 생성
        playerCamera = GetComponentInChildren<Camera>();
        if (playerCamera == null)
        {
            GameObject camObj = new GameObject("PlayerCamera");
            camObj.transform.SetParent(transform);
            camObj.transform.localPosition = new Vector3(0, 0.6f, 0);
            playerCamera = camObj.AddComponent<Camera>();
        }
        
        currentHealth = maxHealth;
        
        // 회전 잠금 (물리 회전 방지)
        rb.constraints = RigidbodyConstraints.FreezeRotation;
        
        // 마우스 커서 숨기기
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
        
        Debug.Log("=== 3D 슈팅 게임 ===");
        Debug.Log("WASD: 이동 | Space: 점프");
        Debug.Log("마우스: 시점 | 좌클릭: 발사");
        Debug.Log("ESC: 커서 해제\n");
    }
    
    void Update()
    {
        HandleMouseLook();
        HandleShooting();
        
        // ESC로 커서 해제
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
        }
    }
    
    void FixedUpdate()
    {
        HandleMovement();
    }
    
    // ========== 이동 처리 ==========
    void HandleMovement()
    {
        // 입력
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");
        
        // 이동 방향 (로컬 기준)
        Vector3 movement = transform.right * horizontal + transform.forward * vertical;
        movement = movement.normalized * moveSpeed;
        
        // 현재 Y 속도 유지 (점프/중력)
        movement.y = rb.velocity.y;
        
        // 속도 적용
        rb.velocity = movement;
        
        // 점프
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
        }
    }
    
    // ========== 마우스 시점 ==========
    void HandleMouseLook()
    {
        float mouseX = Input.GetAxis("Mouse X") * mouseSensitivity;
        float mouseY = Input.GetAxis("Mouse Y") * mouseSensitivity;
        
        // 좌우 회전 (Y축)
        transform.Rotate(Vector3.up * mouseX);
        
        // 상하 시점 (X축)
        cameraRotationX -= mouseY;
        cameraRotationX = Mathf.Clamp(cameraRotationX, -90f, 90f);
        
        if (playerCamera != null)
        {
            playerCamera.transform.localRotation = Quaternion.Euler(cameraRotationX, 0, 0);
        }
    }
    
    // ========== 슈팅 ==========
    void HandleShooting()
    {
        if (Input.GetMouseButton(0) && Time.time >= nextFireTime)
        {
            Shoot();
            nextFireTime = Time.time + fireRate;
        }
    }
    
    void Shoot()
    {
        Debug.Log("[발사!]");
        
        // 총알 생성 (Prefab이 없으면 기본 Sphere)
        GameObject bullet;
        Vector3 spawnPos = playerCamera.transform.position + playerCamera.transform.forward * 1f;
        
        if (bulletPrefab != null)
        {
            bullet = Instantiate(bulletPrefab, spawnPos, playerCamera.transform.rotation);
        }
        else
        {
            // 기본 총알 (Sphere)
            bullet = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            bullet.transform.position = spawnPos;
            bullet.transform.localScale = Vector3.one * 0.2f;
            bullet.GetComponent<Renderer>().material.color = Color.yellow;
        }
        
        // Rigidbody 추가
        Rigidbody bulletRb = bullet.GetComponent<Rigidbody>();
        if (bulletRb == null)
        {
            bulletRb = bullet.AddComponent<Rigidbody>();
        }
        
        bulletRb.useGravity = false;
        bulletRb.collisionDetectionMode = CollisionDetectionMode.Continuous;
        
        // 총알 스크립트 추가
        Bullet bulletScript = bullet.AddComponent<Bullet>();
        bulletScript.damage = 25;
        
        // 발사
        bulletRb.velocity = playerCamera.transform.forward * bulletSpeed;
        
        // 3초 후 삭제
        Destroy(bullet, 3f);
    }
    
    // ========== 지면 체크 ==========
    void OnCollisionStay(Collision collision)
    {
        // 바닥과 접촉 중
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
    
    // ========== 데미지 받기 ==========
    public void TakeDamage(int damage)
    {
        currentHealth -= damage;
        
        Debug.Log($"[피격!] -{damage} HP (남은 체력: {currentHealth}/{maxHealth})");
        
        if (currentHealth <= 0)
        {
            Die();
        }
    }
    
    void Die()
    {
        Debug.Log("========================================");
        Debug.Log("           GAME OVER");
        Debug.Log("========================================");
        
        // 게임 오브젝트 비활성화
        gameObject.SetActive(false);
    }
}

// ========== 총알 ==========
public class Bullet : MonoBehaviour
{
    public int damage = 25;
    
    void OnCollisionEnter(Collision collision)
    {
        Debug.Log("총알이 " + collision.gameObject.name + "에 명중!");
        
        // 적에게 데미지
        Enemy enemy = collision.gameObject.GetComponent<Enemy>();
        if (enemy != null)
        {
            enemy.TakeDamage(damage);
        }
        
        // 총알 파괴
        Destroy(gameObject);
    }
}

// ========== 적 ==========
public class Enemy : MonoBehaviour
{
    [Header("스탯")]
    public int maxHealth = 100;
    private int currentHealth;
    public float moveSpeed = 3f;
    public float attackRange = 2f;
    public int attackDamage = 15;
    
    [Header("색상")]
    public Color normalColor = Color.red;
    public Color hitColor = Color.white;
    
    private Transform player;
    private Renderer enemyRenderer;
    private Rigidbody rb;
    private bool isAlive = true;
    
    void Start()
    {
        currentHealth = maxHealth;
        rb = GetComponent<Rigidbody>();
        enemyRenderer = GetComponent<Renderer>();
        
        // Rigidbody 설정
        if (rb != null)
        {
            rb.constraints = RigidbodyConstraints.FreezeRotation;
        }
        
        // 플레이어 찾기
        GameObject playerObj = GameObject.FindGameObjectWithTag("Player");
        if (playerObj != null)
        {
            player = playerObj.transform;
        }
        
        // 색상 설정
        if (enemyRenderer != null)
        {
            enemyRenderer.material.color = normalColor;
        }
    }
    
    void Update()
    {
        if (!isAlive || player == null)
            return;
        
        // 플레이어와의 거리
        float distance = Vector3.Distance(transform.position, player.position);
        
        if (distance <= attackRange)
        {
            // 공격 범위 내: 공격
            AttackPlayer();
        }
        else if (distance <= 15f)
        {
            // 추적 범위 내: 이동
            ChasePlayer();
        }
    }
    
    void ChasePlayer()
    {
        // 플레이어 방향
        Vector3 direction = (player.position - transform.position).normalized;
        
        // 이동 (Rigidbody 사용)
        if (rb != null)
        {
            Vector3 movement = direction * moveSpeed * Time.deltaTime;
            movement.y = rb.velocity.y;  // Y축 속도 유지
            rb.velocity = new Vector3(movement.x, movement.y, movement.z);
        }
        else
        {
            transform.position += direction * moveSpeed * Time.deltaTime;
        }
        
        // 플레이어를 바라봄
        transform.LookAt(new Vector3(player.position.x, transform.position.y, player.position.z));
    }
    
    void AttackPlayer()
    {
        // 간단한 공격 (1초마다)
        if (Time.frameCount % 60 == 0)
        {
            Debug.Log($"[{gameObject.name}] 플레이어 공격!");
            
            PlayerController playerController = player.GetComponent<PlayerController>();
            if (playerController != null)
            {
                playerController.TakeDamage(attackDamage);
            }
        }
    }
    
    public void TakeDamage(int damage)
    {
        if (!isAlive)
            return;
        
        currentHealth -= damage;
        
        Debug.Log($"[{gameObject.name}] -{damage} HP (남은 체력: {currentHealth}/{maxHealth})");
        
        // 피격 효과
        StartCoroutine(HitEffect());
        
        if (currentHealth <= 0)
        {
            Die();
        }
    }
    
    IEnumerator HitEffect()
    {
        if (enemyRenderer != null)
        {
            enemyRenderer.material.color = hitColor;
            yield return new WaitForSeconds(0.1f);
            enemyRenderer.material.color = normalColor;
        }
    }
    
    void Die()
    {
        isAlive = false;
        
        Debug.Log($"★ [{gameObject.name}] 처치! ★");
        
        // 오브젝트 파괴
        Destroy(gameObject, 0.5f);
    }
}

// ========== 게임 매니저 ==========
public class PhysicsGameManager : MonoBehaviour
{
    public GameObject playerPrefab;
    public GameObject enemyPrefab;
    
    void Start()
    {
        Debug.Log("========================================");
        Debug.Log("       Unity Physics 슈팅 게임");
        Debug.Log("========================================\n");
        
        // 플레이어 생성 (Prefab이 없으면 기본 생성)
        CreatePlayer();
        
        // 지면 생성
        CreateGround();
        
        // 적 생성
        StartCoroutine(SpawnEnemies());
        
        Debug.Log("게임 시작!\n");
    }
    
    void CreatePlayer()
    {
        GameObject player = GameObject.FindGameObjectWithTag("Player");
        
        if (player == null)
        {
            if (playerPrefab != null)
            {
                player = Instantiate(playerPrefab, Vector3.up * 2f, Quaternion.identity);
            }
            else
            {
                // 기본 플레이어 생성
                player = GameObject.CreatePrimitive(PrimitiveType.Capsule);
                player.name = "Player";
                player.tag = "Player";
                player.transform.position = Vector3.up * 2f;
                
                player.AddComponent<Rigidbody>();
                player.AddComponent<PlayerController>();
            }
        }
    }
    
    void CreateGround()
    {
        GameObject ground = GameObject.CreatePrimitive(PrimitiveType.Plane);
        ground.name = "Ground";
        ground.tag = "Ground";
        ground.transform.position = Vector3.zero;
        ground.transform.localScale = new Vector3(10, 1, 10);
        
        // 색상
        ground.GetComponent<Renderer>().material.color = Color.gray;
    }
    
    IEnumerator SpawnEnemies()
    {
        yield return new WaitForSeconds(2f);
        
        for (int i = 0; i < 3; i++)
        {
            SpawnEnemy();
            yield return new WaitForSeconds(3f);
        }
    }
    
    void SpawnEnemy()
    {
        Vector3 spawnPos = new Vector3(Random.Range(-8f, 8f), 1f, Random.Range(-8f, 8f));
        
        GameObject enemy;
        
        if (enemyPrefab != null)
        {
            enemy = Instantiate(enemyPrefab, spawnPos, Quaternion.identity);
        }
        else
        {
            // 기본 적 생성
            enemy = GameObject.CreatePrimitive(PrimitiveType.Capsule);
            enemy.name = "Enemy_" + Random.Range(1000, 9999);
            enemy.tag = "Enemy";
            enemy.transform.position = spawnPos;
            
            enemy.AddComponent<Rigidbody>();
            enemy.AddComponent<Enemy>();
        }
        
        Debug.Log($"[적 생성] {enemy.name} 출현!");
    }
}
```

### 실행 방법

1. Unity에서 빈 GameObject 생성, 이름을 "GameManager"로 변경
2. `PhysicsGameManager` 스크립트를 GameManager에 추가
3. 재생하면 자동으로 플레이어, 지면, 적이 생성됨
4. **Player 태그**와 **Enemy 태그**, **Ground 태그**가 Unity에 등록되어 있어야 함
   - Edit > Project Settings > Tags and Layers에서 추가

### 조작법
- **WASD**: 이동
- **Space**: 점프
- **마우스**: 시점 조절
- **좌클릭**: 발사
- **ESC**: 마우스 커서 표시

---

## 정리

### 오늘 배운 내용
1. Rigidbody를 통한 물리 시뮬레이션
2. Collider의 종류와 Trigger 설정
3. OnCollisionEnter, OnTriggerEnter 충돌 감지
4. Raycast를 통한 거리 감지
5. 물리 기반 3D 슈팅 게임 구현

### 게임 개발에서의 활용
- **Rigidbody**: 캐릭터 이동, 발사체, 물리 퍼즐
- **Collider**: 충돌 감지, 아이템 획득, 데미지 판정
- **Raycast**: 총 조준, 시야 감지, 지형 체크

### 물리 최적화 팁
- 불필요한 Rigidbody 사용 자제
- Collider 크기 최소화
- Kinematic Rigidbody 활용 (물리 연산 없이 충돌만)

### 다음 시간 예고
Unity UI 시스템을 학습하여 게임 인터페이스를 만드는 방법을 배웁니다.

