# Lift-Off 씬 원본 동작 정리 (app.d2a55fb1.js)

## 1. Cannon.js 중력

- **위치**: `this.physics.world.gravity.set(0, -9.82, 0)` (line 23169)
- **의미**: 지구 중력 -9.82 m/s², Y축 아래 방향

## 2. Enter / Space 키 입력 시 Y축 이동

### Space 키 입력 시
- `boostPower.space`: `[0, 10, 0]` (line 22451)
  - X=0, Y=10, Z=0 → 위쪽(Y+)으로 가속
- `applyForce(x, y, z)` 가 `body.applyForce()`로 전달됨 (line 23160-23161)
- `isSpaceKeyPressed()`: Space를 누르고 있으면 `space[1]`(10) 반환, 아니면 0
- Space를 누르면 매 10fps마다 `applyForce(0, 10, 0)` 적용

### 연속 가속 (increasePowerRocketProgressively)
- Space를 한 번이라도 누르면 `isUserPressedSpaceOnce = true`
- `space[1]`이 75 미만일 때 5씩 증가 (최대 75)
- 따라서 10 → 15 → 20 → ... → 75 까지 점진적으로 추력 증가

### Y 위치
- `physics.objectsToUpdate[0].body.position.y` 가 Cannon.js 시뮬레이션에 의해 갱신
- 중력(-9.82) + 추력(Space 시 +10~75)의 합으로 위/아래로 이동

## 3. Fire 파티클 – 물방울(teardrop) 형태

### 생성 조건
- `reduced20FPS` (약 50ms마다)에서 **Space를 누르고 있을 때만** `addParticles()` 호출

### 생성 위치 (로켓 로컬 좌표)
- **타입 1** (기본): `[0.5*rand, 0.5*rand-12, 0.5*rand]` – 노즐 바로 아래, XZ 매우 좁음
- **타입 2 "S"**: `[0.5*rand, 0.5*rand-16.5, 0.5*rand]` – 더 아래쪽, XZ 좁음
- **타입 3 "X"**: `[±3, -19±4, ±3]` – 더 아래쪽 넓은 영역

### 속도
- **타입 1, 2**: `[0, -5, 0]` – 아래로 일정
- **타입 3**: `[±2, -5, ±2]` – 아래 + 좌우 확산

### 감속 (드래그)
- `velocity`에 `0.1 * dt`만큼 감쇠
- 위쪽(노즐)에서는 빠르고, 아래로 갈수록 느려져 물방울 형태 생성

### 물방울 형태 비결
1. 노즐 부근에서 **매우 좁은 XZ**로 생성
2. **아래 방향 초속** `[0, -5, 0]`
3. **감쇠**로 아래로 갈수록 느려짐
4. **alpha/size 스플라인**으로 아래쪽에서 페이드아웃
