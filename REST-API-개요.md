# REST API 개요

> 주전자닷컴 REST API의 기본 사용법을 설명합니다.

## Base URL

```
Production: https://api.zuzunza.com/v1
```

## 인증

모든 API 요청에는 Role 토큰이 필요합니다.

```http
Authorization: Bearer <access_token>
```

### 토큰 발급

```http
POST /auth/token
Content-Type: application/json

{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret"
}
```

**응답:**
```json
{
  "access_token": "eyJhbG...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "dGhpcy..."
}
```

## 공통 헤더

| 헤더 | 필수 | 설명 |
|------|-----|------|
| `Authorization` | ✅ | Bearer 토큰 |
| `Content-Type` | ✅ | `application/json` |
| `X-Request-ID` | ❌ | 요청 추적용 UUID |
| `Accept-Language` | ❌ | 응답 언어 (ko, en, ja) |

## 응답 형식

### 성공 응답

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 100
  }
}
```

### 에러 응답

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "요청이 올바르지 않습니다",
    "details": [ ... ]
  }
}
```

## 에러 코드

| 코드 | HTTP 상태 | 설명 |
|------|----------|------|
| `UNAUTHORIZED` | 401 | 인증 필요 |
| `FORBIDDEN` | 403 | 권한 없음 |
| `NOT_FOUND` | 404 | 리소스 없음 |
| `RATE_LIMITED` | 429 | 요청 한도 초과 |
| `INTERNAL_ERROR` | 500 | 서버 오류 |

## Rate Limiting

| 플랜 | 요청 한도 |
|------|----------|
| Free | 100 req/min |
| Pro | 1,000 req/min |
| Enterprise | 무제한 |

초과 시 `429 Too Many Requests` 응답과 함께:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1706597400
```

## 주요 엔드포인트

### 사용자

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/users/me` | 현재 사용자 정보 |
| PATCH | `/users/me` | 프로필 수정 |
| GET | `/users/:id` | 사용자 조회 |

### 프로젝트

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/projects` | 프로젝트 목록 |
| POST | `/projects` | 프로젝트 생성 |
| GET | `/projects/:id` | 프로젝트 상세 |
| PATCH | `/projects/:id` | 프로젝트 수정 |
| DELETE | `/projects/:id` | 프로젝트 삭제 |

### 에셋

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/assets` | 에셋 목록 |
| POST | `/assets/upload` | 에셋 업로드 |
| DELETE | `/assets/:id` | 에셋 삭제 |

## 페이지네이션

```http
GET /projects?page=2&per_page=20
```

응답 `meta` 필드:
```json
{
  "page": 2,
  "per_page": 20,
  "total": 150,
  "total_pages": 8
}
```

## 필터링 & 정렬

```http
GET /projects?status=published&sort=-created_at&include=owner
```

| 파라미터 | 설명 |
|---------|------|
| `status` | 필터: draft, published, archived |
| `sort` | 정렬: created_at, -created_at (내림차순) |
| `include` | 관계 포함: owner, assets |

## SDK

공식 SDK를 사용하면 더 쉽게 API를 호출할 수 있습니다.

```bash
npm install @zuzunza/sdk
```

```javascript
import { ZuzunzaClient } from '@zuzunza/sdk';

const client = new ZuzunzaClient({
  clientId: 'your_client_id',
  clientSecret: 'your_client_secret'
});

const projects = await client.projects.list();
```

## 관련 문서

- [[API 인증 가이드]]
- [[WebSocket API]]
- [[에러 코드 전체 목록]]

---

*마지막 수정: 2026-01-30*
