# 백엔드 주니어 3년차 기술 면접 질문

> 시니어 개발자 관점에서 본 프로젝트의 아키텍처와 설계에 대한 심화 질문

---

## 1. 마이크로서비스 아키텍처 (MSA) 설계

### 1.1 서비스 분리 전략
**Q1.** 현재 프로젝트는 Express, Process, SSE 세 개의 백엔드 서비스로 분리되어 있습니다. 각 서비스를 분리한 기준은 무엇인가요? 도메인 기반(DDD)인가요, 아니면 기능 기반인가요?

**Q2.** 만약 게시물에 댓글 기능을 추가한다면, 별도의 마이크로서비스로 분리하시겠습니까? 아니면 기존 서비스에 추가하시겠습니까? 그 이유는?

**Q3.** 현재 구조에서 서비스 간 강결합(tight coupling)이 발생할 수 있는 부분이 있나요? 있다면 어떻게 개선하시겠습니까?

### 1.2 MSA의 트레이드오프
**Q4.** 이 프로젝트를 모놀리식으로 개발하는 것과 비교했을 때, MSA로 구현하면서 겪게 되는 단점은 무엇인가요?

**Q5.** 현재 규모의 프로젝트에서 MSA가 과도한 설계(over-engineering)라고 생각하시나요? 이유를 설명해주세요.

---

## 2. 캐싱 전략 (Redis)

### 2.1 Cache-Aside 패턴
**Q6.** Express 서버에서 Redis를 Cache-Aside 패턴으로 사용하고 있습니다. 이 패턴의 장단점은 무엇인가요?

**Q7.** 현재 코드에서 캐시 미스(cache miss) 시 Supabase에서 데이터를 가져오지만, 다시 Redis에 저장하지 않습니다. 이것이 문제가 될 수 있을까요?

```javascript
// 현재 코드 (fuzzy-octo-broccoli-express/app.js:34-66)
if (cachedPosts.length > 0) {
  return res.status(200).json({ posts: parsedPosts, source: 'Redis Cache' });
}
// Supabase에서 가져오지만 Redis에 다시 저장하지 않음
const { data: supabasePosts, error } = await supabase
  .from('posts')
  .select('*')
  ...
```

**Q8.** Redis가 다운되었을 때, 서비스는 Supabase로 폴백합니다. 하지만 Redis 복구 후에도 데이터가 비어있을 수 있습니다. 이 문제를 어떻게 해결하시겠습니까?

### 2.2 캐시 일관성 (Cache Coherence)
**Q9.** Process 서비스에서 새 게시물을 Redis에 `lPush`하고 있습니다. Express 서비스에서는 `lRange(0, 9)`로 최근 10개만 가져옵니다. 시간이 지나면 Redis 리스트가 무한정 커질 수 있는데, 이를 어떻게 관리하시겠습니까?

**Q10.** Supabase에서 게시물을 직접 삭제하거나 수정하면 Redis 캐시와 불일치가 발생합니다. 캐시 무효화(cache invalidation) 전략을 어떻게 구현하시겠습니까?

---

## 3. 메시징 시스템 (Google Cloud Pub/Sub)

### 3.1 Pub/Sub 패턴 설계
**Q11.** 현재 `broccoli-topic-sub`와 `broccoli-topic-sub2` 두 개의 구독(subscription)이 있습니다. 왜 하나의 토픽에 두 개의 구독을 만들었나요?

**Q12.** Pub/Sub를 사용하지 않고 Express에서 직접 DB에 쓰는 것과 비교했을 때, 현재 구조의 장점은 무엇인가요?

**Q13.** 메시지 처리 중 에러가 발생하면 어떻게 되나요? 재시도(retry) 로직이 있나요? Dead Letter Queue는 고려하셨나요?

### 3.2 메시지 순서와 멱등성
**Q14.** Pub/Sub는 메시지 순서를 보장하지 않을 수 있습니다. 게시물이 순서대로 저장되지 않으면 문제가 될까요?

**Q15.** 네트워크 문제로 같은 메시지가 두 번 전달되면(at-least-once delivery), 게시물이 중복 저장될 수 있습니다. 멱등성(idempotency)을 어떻게 보장하시겠습니까?

```javascript
// 현재 코드 (fuzzy-octo-broccoli-process/app.js:43-65)
subscription.on('message', async (message) => {
  await redis.lPush('ltsposts', JSON.stringify(JSON.parse(message.data.toString())));
  await supabase.from('posts').insert(JSON.parse(message.data.toString()));
  message.ack();
});
```

---

## 4. 실시간 통신 (SSE - Server-Sent Events)

### 4.1 SSE vs WebSocket
**Q16.** SSE를 사용한 이유는 무엇인가요? WebSocket과 비교했을 때 어떤 장단점이 있나요?

**Q17.** SSE는 단방향 통신입니다. 만약 클라이언트가 서버에 메시지를 보내야 한다면(예: 좋아요 버튼 클릭), 어떻게 구현하시겠습니까?

### 4.2 확장성 문제
**Q18.** 현재 SSE 서버에 1000명의 사용자가 동시 접속하면 어떤 문제가 발생할까요?

```javascript
// 현재 코드 (fuzzy-octo-broccoli-sse/app.js:21-38)
app.get("/sse", (req, res) => {
  res.writeHead(200, headers);
  subscription.on('message', message => {
    res.write(`data: event\n\n`);
    message.ack();
  });
});
```

**Q19.** 위 코드에서 각 SSE 연결마다 새로운 Pub/Sub 리스너를 등록합니다. 이것이 메모리 누수나 성능 문제를 일으킬 수 있을까요?

**Q20.** 서버가 재시작되면 모든 SSE 연결이 끊깁니다. 클라이언트 측에서 재연결(reconnection) 로직을 어떻게 구현해야 할까요?

---

## 5. 데이터베이스 (Supabase/PostgreSQL)

### 5.1 트랜잭션과 데이터 일관성
**Q21.** Process 서비스에서 Redis와 Supabase에 순차적으로 데이터를 저장합니다. Redis는 성공했지만 Supabase는 실패하면 어떻게 되나요?

```javascript
await redis.lPush('ltsposts', ...);  // 성공
await supabase.from('posts').insert(...);  // 실패 가능
message.ack();  // ACK는 어디서?
```

**Q22.** 분산 트랜잭션(distributed transaction)을 보장하려면 어떻게 해야 하나요? Saga 패턴을 들어보셨나요?

### 5.2 쿼리 최적화
**Q23.** `supabase.from('posts').select('*').order('createdAt', { ascending: false }).range(0, 9)`에서 인덱스는 어떻게 설정해야 할까요?

**Q24.** 게시물이 100만 개가 되면 현재 쿼리가 느려질까요? 페이지네이션을 개선할 방법이 있나요?

---

## 6. 에러 핸들링과 복원력 (Resilience)

### 6.1 서비스 장애 대응
**Q25.** Redis가 다운되었을 때 코드는 어떻게 동작하나요? Graceful degradation이 잘 구현되어 있나요?

**Q26.** Supabase 연결이 끊어졌을 때 재연결 로직이 있나요? `connectToSupabase()`만 호출하면 충분한가요?

```javascript
if (!supabase) {
  console.log('Supabase not initialized. Reconnecting...');
  connectToSupabase();  // 이것만으로 충분한가?
}
```

**Q27.** Circuit Breaker 패턴을 들어보셨나요? 이 프로젝트에 적용한다면 어디에 적용하시겠습니까?

### 6.2 에러 로그와 모니터링
**Q28.** 현재 에러를 `console.log`로만 출력하고 있습니다. 프로덕션 환경에서는 어떤 로깅 전략을 사용하시겠습니까?

**Q29.** 서비스 장애를 빠르게 감지하려면 어떤 메트릭(metric)을 모니터링해야 할까요?

---

## 7. 보안 (Security)

### 7.1 인증/인가
**Q30.** 현재 API에 인증이 없습니다. JWT를 추가한다면 어디에 구현하시겠습니까? API Gateway를 고려해보셨나요?

**Q31.** CORS가 모든 도메인을 허용하고 있습니다(`app.use(cors())`). 프로덕션에서는 어떻게 설정해야 할까요?

### 7.2 데이터 검증
**Q32.** Pub/Sub 메시지를 검증 없이 바로 DB에 저장합니다. 악의적인 데이터가 들어오면 어떻게 방어하시겠습니까?

```javascript
await supabase.from('posts')
  .insert(JSON.parse(message.data.toString()))  // 검증 없음!
```

**Q33.** SQL Injection 공격이 가능한가요? Supabase 클라이언트는 어떻게 방어하나요?

---

## 8. 성능과 확장성 (Performance & Scalability)

### 8.1 수평 확장 (Horizontal Scaling)
**Q34.** Express 서버를 여러 인스턴스로 복제하면(scale-out) 문제가 발생할까요? 상태를 공유하는 부분이 있나요?

**Q35.** Process 서비스를 여러 인스턴스로 실행하면 같은 Pub/Sub 메시지를 중복 처리할까요?

**Q36.** 로드 밸런서를 추가한다면 어떤 알고리즘을 사용하시겠습니까? (Round-robin, Least connections, etc.)

### 8.2 부하 테스트
**Q37.** 이 시스템의 병목 지점(bottleneck)은 어디일까요?

**Q38.** 초당 1000개의 게시물이 생성된다면, 현재 아키텍처가 버틸 수 있을까요? 어디를 개선해야 할까요?

---

## 9. 인프라 (Infrastructure)

### 9.1 Docker & Docker Compose
**Q39.** 각 서비스의 Dockerfile에서 개선할 점이 있나요? Multi-stage build를 고려해보셨나요?

**Q40.** Docker Compose는 개발 환경용입니다. 프로덕션에서는 어떤 오케스트레이션 도구를 사용하시겠습니까?

### 9.2 Kubernetes
**Q41.** README에 "k8s는 미완입니다"라고 되어 있습니다. Kubernetes로 마이그레이션한다면 어떤 리소스를 만들어야 할까요? (Deployment, Service, ConfigMap, etc.)

**Q42.** ConfigMap vs Secret의 차이는 무엇인가요? 환경 변수를 어디에 저장하시겠습니까?

---

## 10. 코드 품질과 개선 (Code Quality)

### 10.1 리팩토링 기회
**Q43.** Express와 Process 서비스에 중복 코드가 많습니다. 어떻게 공통화하시겠습니까?

```javascript
// 두 서비스 모두 동일한 코드
const connectToRedis = async () => { ... };
const connectToSupabase = () => { ... };
```

**Q44.** `JSON.parse(message.data.toString())`이 여러 번 반복됩니다. 가독성과 유지보수성을 높이려면?

**Q45.** 현재 에러 핸들링이 일관성이 없습니다. 에러 처리 전략을 어떻게 통일하시겠습니까?

### 10.2 테스트
**Q46.** 이 프로젝트에 단위 테스트를 추가한다면 어떤 부분을 먼저 테스트하시겠습니까?

**Q47.** Pub/Sub나 SSE 같은 비동기 시스템은 어떻게 테스트하시겠습니까?

**Q48.** 통합 테스트(integration test) 환경을 구성하려면 무엇이 필요할까요?

---

## 11. 시스템 설계 심화

### 11.1 확장 계획
**Q49.** 사용자가 100만 명으로 증가한다면, 현재 아키텍처를 어떻게 발전시키시겠습니까?

**Q50.** 글로벌 서비스로 확장한다면 어떤 문제가 생기고, 어떻게 해결하시겠습니까? (CDN, 지역별 배포, 데이터 레플리케이션 등)

### 11.2 대안 설계
**Q51.** Redis 대신 Memcached를 사용하면 어떤 차이가 있을까요?

**Q52.** Pub/Sub 대신 Kafka를 사용하면 어떤 장단점이 있을까요?

**Q53.** 이벤트 소싱(Event Sourcing) 패턴을 적용한다면 어떻게 구현하시겠습니까?

---

## 12. 실무 경험 기반 질문

**Q54.** 이 프로젝트를 진행하면서 가장 어려웠던 부분은 무엇이었나요? 어떻게 해결하셨나요?

**Q55.** MSA를 처음 도입하면서 예상하지 못했던 문제가 있었나요?

**Q56.** 프로덕션에 배포한다면 가장 먼저 개선하고 싶은 부분은 무엇인가요?

**Q57.** 팀원에게 이 아키텍처를 설명한다면 어떻게 설명하시겠습니까?

**Q58.** 이 프로젝트에서 배운 점과 아쉬운 점을 각각 3가지씩 말씀해주세요.

---

## 평가 기준

### 주니어 3년차에게 기대하는 수준:
- ✅ 기본 개념 이해 (캐싱, Pub/Sub, MSA 등)
- ✅ 코드 레벨 문제 파악 능력
- ✅ 간단한 개선 방안 제시
- ✅ 트레이드오프 이해

### 우수한 답변:
- 🌟 구체적인 사례와 수치 제시
- 🌟 대안 비교 및 근거 있는 선택
- 🌟 실무 경험 기반 인사이트
- 🌟 확장성과 유지보수성 고려

### 시니어로의 성장 가능성:
- 🚀 아키텍처 전체를 조망하는 시각
- 🚀 비즈니스 가치 연결
- 🚀 팀 협업과 커뮤니케이션
- 🚀 지속적 학습과 개선 의지

---

**참고:** 모든 질문에 정답이 있는 것은 아닙니다. 중요한 것은 논리적 사고 과정과 트레이드오프를 고려하는 능력입니다.
