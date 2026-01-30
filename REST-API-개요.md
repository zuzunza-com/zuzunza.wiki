# REST API 개요

> 주전자닷컴 REST API의 기본 사용법을 설명합니다.

## API 시스템 구조

주전자닷컴은 3가지 API 시스템을 사용합니다:

| API | 용도 | Base URL |
|-----|------|----------|
| **Supabase** | 데이터베이스, 인증 | `https://api.zuzunza.com` |
| **xzase** | 고급 인증, ZVM 실행 | `/api/xzase/v1` |
| **zase** | 게임 에셋 서비스 | `/api/game/zase/v1` |

---

## 1. Supabase API

Supabase는 PostgreSQL 기반의 데이터베이스 및 인증 서비스입니다.

### Base URL

```
https://api.zuzunza.com
```

### 인증 헤더

```http
apikey: <SUPABASE_ANON_KEY>
Authorization: Bearer <access_token>
```

### 주요 엔드포인트

| 경로 | 설명 |
|------|------|
| `/auth/v1/signup` | 회원가입 |
| `/auth/v1/token?grant_type=password` | 로그인 |
| `/auth/v1/user` | 현재 사용자 정보 |
| `/rest/v1/<table>` | PostgREST API |

### PostgREST 사용 예시

```http
# 데이터 조회
GET /rest/v1/posts?select=*&limit=10
apikey: <SUPABASE_ANON_KEY>

# 데이터 삽입
POST /rest/v1/posts
Content-Type: application/json
apikey: <SUPABASE_ANON_KEY>
Authorization: Bearer <access_token>

{ "title": "제목", "content": "내용" }
```

---

## 2. xzase API (eXtend ZUZUNZA Arcading Service Environment)

고급 인증 및 ZVM(ZUZUNZA Virtual Machine) 실행 시스템입니다.

### Base URL

```
/api/xzase/v1
```

### OpenAPI 스펙

```http
GET /api/xzase/v1
```

OpenAPI 3.0 스펙을 JSON으로 반환합니다.

### 인증 (/authenticate)

5가지 인증 모드(p:1~5)를 지원합니다.

#### p:1 - 토큰 요청

```http
POST /api/xzase/v1/authenticate
Content-Type: application/json

{
  "p": "1",
  "origin": "https://example.zuzunza.com"
}
```

**응답:**
```json
{
  "j": "<PEM + password hash shuffled with origin>",
  "pubKey": "<public key material>",
  "ppt": "<origin pattern>",
  "result": "ok"
}
```

#### p:2 - Seed 검증

```http
POST /api/xzase/v1/authenticate
Content-Type: application/json

{
  "p": "2",
  "seed": "<mixed authentication token>"
}
```

#### p:3 - Origin 실패 처리

```http
POST /api/xzase/v1/authenticate
Content-Type: application/json

{
  "p": "3",
  "result": "ORIGIN_FAIL"
}
```

### ZVM 복호화 (/decrypt)

ZVM 스크립트를 복호화하고 ZVM_SEED를 반환합니다.

```http
POST /api/xzase/v1/decrypt
Content-Type: application/json

{
  "zvm": "<encrypted ZVM script>",
  "acl": "<ACL identifier>"
}
```

**응답:**
```json
{
  "success": true,
  "zvm_seed": "<decrypted seed>",
  "result": { ... }
}
```

### ZVM 실행 (/zvm)

ACL 권한 검사 후 ZVM 스크립트를 실행합니다.

```http
POST /api/xzase/v1/zvm
Content-Type: application/json

{
  "script": "<ZVM script>",
  "acl": "<ACL permission>",
  "params": { ... }
}
```

---

## 3. zase API (ZUZUNZA Arcading Service Environment)

게임 에셋 및 파싱 서비스입니다.

### Base URL

```
/api/game/zase/v1
/api/game/zase/v2
```

### 게임 파싱 (v1)

```http
POST /api/game/zase/v1/parse
Content-Type: application/json

{
  "gameId": "<game identifier>",
  "type": "swf|html5"
}
```

### v2 API

v2는 향상된 에셋 처리 기능을 제공합니다.

```http
GET /api/game/zase/v2?id=<game_id>
```

---

## 공통 응답 형식

### 성공 응답

```json
{
  "success": true,
  "data": { ... }
}
```

### 에러 응답

```json
{
  "success": false,
  "error": "<error_code>",
  "message": "에러 메시지"
}
```

## 에러 코드

| 코드 | 설명 |
|------|------|
| `UNAUTHORIZED` | 인증 필요 |
| `FORBIDDEN` | 권한 없음 |
| `INVALID_SEED_FORMAT` | Seed 형식 오류 |
| `ORIGIN_MISMATCH` | Origin 불일치 |
| `RATE_LIMIT` | 요청 한도 초과 |

## 보안 헤더

xzase는 추가 보안 헤더를 지원합니다:

| 헤더 | 설명 |
|------|------|
| `X-Origin` | Origin 검증용 |
| `X-Request-ID` | 요청 추적용 UUID |

## 관련 문서

- [[개발자 가이드]]
- [[플랫폼 구조 개요]]
- [[xzase 인증 상세]]

---

*마지막 수정: 2026-01-30*
