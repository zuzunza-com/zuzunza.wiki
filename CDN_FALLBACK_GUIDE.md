# CDN 자동 Fallback 시스템 가이드

## 개요

주전자 v4에는 rv.zuzunza.com (무료)과 cdn.zuzunza.com (유료) 두 가지 CDN을 자동으로 관리하는 시스템이 구현되어 있습니다.

### 주요 기능

1. **자동 Fallback**: rv.zuzunza.com 로딩 실패 시 자동으로 cdn.zuzunza.com으로 전환
2. **사용량 추적**: 유료 CDN(cdn.zuzunza.com) 사용량을 데이터베이스에 기록
3. **URL 정규화**: 다양한 레거시 URL을 자동으로 표준 형식으로 변환
4. **투명한 동작**: 개발자나 사용자의 개입 없이 자동으로 작동

## 아키텍처

```
┌─────────────────┐
│  프론트엔드     │
│  (JavaScript)   │
│  cdn-fallback.js│
└────────┬────────┘
         │
         │ 1. 이미지 로딩 시도 (rv.zuzunza.com)
         │
         ├─ 성공 → 표시
         │
         └─ 실패 → 2. Fallback (cdn.zuzunza.com)
                    │
                    └─ 3. API 로깅 (/api/v1/cdn/log)
                         │
                         └─ DB 기록 (zuzn_cdn_usage_log)
```

## 설치 방법

### 1. 데이터베이스 마이그레이션

CDN 사용량 로그 테이블을 생성합니다.

```bash
# Python 스크립트로 마이그레이션
cd /srv/zuzunza_v4
python migrations/run_migration.py
```

또는

```bash
# SQL 파일로 직접 실행
mysql -u root -p ZUZUNZA5 < migrations/add_cdn_usage_log.sql
```

### 2. 서버 재시작

변경사항을 적용하기 위해 서버를 재시작합니다.

```bash
# Gunicorn 재시작
sudo systemctl restart gunicorn

# 또는 start.sh 사용
./start.sh
```

## 사용 방법

### 백엔드 (Python)

#### URL 정규화

```python
from service.cdn_service import normalize_cdn_url

# 레거시 URL을 표준 형식으로 변환
old_url = "https://rv.zuzunza.com/zuzunza/data/file/image.jpg"
new_url = normalize_cdn_url(old_url)
# 결과: "https://data.zuzunza.com/file/image.jpg"
```

#### Primary/Fallback URL 쌍 생성

```python
from service.cdn_service import get_cdn_urls

url = "https://rv.zuzunza.com/myflash/video.swf"
urls = get_cdn_urls(url)
# 결과:
# {
#     'primary': 'https://rv.zuzunza.com/myflash/video.swf',
#     'fallback': 'https://cdn.zuzunza.com/myflash/video.swf'
# }
```

#### CDN 사용 로깅

```python
from service.cdn_service import get_cdn_service
from core.database import get_db

db = next(get_db())
cdn_service = get_cdn_service(db)

cdn_service.log_cdn_usage(
    url="https://cdn.zuzunza.com/myflash/video.swf",
    cdn_type="cdn",  # 'rv' 또는 'cdn'
    resource_type="swf",
    file_size=1024000,  # bytes
    ip_address="127.0.0.1",
    user_agent="Mozilla/5.0...",
    referer="https://www.zuzunza.com/board/..."
)
```

### 프론트엔드 (JavaScript)

CDN fallback 시스템은 자동으로 작동하지만, 수동으로 제어할 수도 있습니다.

#### 자동 모드 (권장)

```html
<!-- 스크립트만 포함하면 자동으로 작동 -->
<script src="/static/js/cdn-fallback.js"></script>

<!-- 이미지는 일반적으로 작성 -->
<img src="https://rv.zuzunza.com/myflash/image.jpg" alt="이미지">
```

#### 수동 Fallback 설정

```html
<img src="https://rv.zuzunza.com/myflash/image.jpg" 
     data-cdn-fallback="https://cdn.zuzunza.com/myflash/image.jpg"
     onerror="CdnFallback.handleError(this)" 
     alt="이미지">
```

#### API 사용

```javascript
// URL 정규화
const normalized = CdnFallback.normalizeUrl(
    "https://rv.zuzunza.com/zuzunza/data/file/image.jpg"
);
console.log(normalized);
// 출력: "https://data.zuzunza.com/file/image.jpg"

// Primary/Fallback URL 쌍 가져오기
const urls = CdnFallback.getCdnUrls("https://rv.zuzunza.com/myflash/video.swf");
console.log(urls);
// 출력:
// {
//     primary: "https://rv.zuzunza.com/myflash/video.swf",
//     fallback: "https://cdn.zuzunza.com/myflash/video.swf"
// }

// 통계 조회
const stats = CdnFallback.getStats();
console.log(stats);
// 출력:
// {
//     totalRequests: 100,
//     primarySuccess: 95,
//     fallbackSuccess: 5,
//     failed: 0,
//     fallbackRate: "5.00%"
// }
```

## API 엔드포인트

### 1. CDN 사용 로그 기록

**POST** `/api/v1/cdn/log`

```json
{
    "url": "https://cdn.zuzunza.com/myflash/video.swf",
    "cdn_type": "cdn",
    "resource_type": "swf",
    "timestamp": "2025-11-09T12:34:56Z"
}
```

**응답**

```json
{
    "success": true,
    "message": "CDN usage logged"
}
```

### 2. URL 변환

**POST** `/api/v1/cdn/convert`

```json
{
    "url": "https://rv.zuzunza.com/zuzunza/data/file/image.jpg"
}
```

**응답**

```json
{
    "primary": "https://data.zuzunza.com/file/image.jpg",
    "fallback": "https://data.zuzunza.com/file/image.jpg",
    "normalized": "https://data.zuzunza.com/file/image.jpg"
}
```

### 3. 사용량 통계 조회

**GET** `/api/v1/cdn/stats?days=7`

**응답**

```json
{
    "period": "Last 7 days",
    "stats": [
        {
            "cdn_type": "rv",
            "request_count": 10000,
            "total_size_bytes": 1073741824,
            "total_size_mb": 1024.0
        },
        {
            "cdn_type": "cdn",
            "request_count": 500,
            "total_size_bytes": 53687091,
            "total_size_mb": 51.2
        }
    ]
}
```

## URL 변환 규칙

| 원본 URL | 변환 결과 |
|---------|-----------|
| `rv.zuzunza.com/zuzunza/data/*` | `data.zuzunza.com/*` |
| `rv.zuzunza.com/zuzunza/illust/data/*` | `rv.zuzunza.com/illust/data/*` |
| `rv.zuzunza.com/zuzunza/myflash/*` | `rv.zuzunza.com/myflash/*` |
| `disk.zuzunza.com/myflash/*` | `rv.zuzunza.com/myflash/*` |
| `www.zuzunza.com/*` | `rv.zuzunza.com/*` |

## 데이터베이스 스키마

### `zuzn_cdn_usage_log` 테이블

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | INT | Primary Key (자동 증가) |
| `url` | VARCHAR(512) | 요청된 URL |
| `cdn_type` | VARCHAR(20) | 'rv' 또는 'cdn' |
| `resource_type` | VARCHAR(50) | 리소스 타입 (image, video, swf 등) |
| `file_size` | BIGINT | 파일 크기 (bytes) |
| `ip_address` | VARCHAR(45) | 요청자 IP |
| `user_agent` | VARCHAR(255) | User Agent |
| `referer` | VARCHAR(512) | Referer |
| `created_at` | DATETIME | 요청 시간 |

### 인덱스

- `idx_cdn_type`: cdn_type에 대한 인덱스
- `idx_created_at`: created_at에 대한 인덱스
- `idx_cdn_created`: (cdn_type, created_at) 복합 인덱스

## 모니터링 및 분석

### 유료 CDN 사용량 확인

```sql
-- 최근 7일간 cdn.zuzunza.com 사용량
SELECT 
    DATE(created_at) as date,
    COUNT(*) as request_count,
    ROUND(SUM(file_size) / 1024 / 1024, 2) as total_mb
FROM zuzn_cdn_usage_log
WHERE cdn_type = 'cdn'
  AND created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

### Fallback 비율 확인

```sql
-- 전체 대비 fallback 비율
SELECT 
    cdn_type,
    COUNT(*) as count,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) as percentage
FROM zuzn_cdn_usage_log
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY cdn_type;
```

### 가장 많이 사용되는 리소스 타입

```sql
-- 리소스 타입별 통계
SELECT 
    resource_type,
    COUNT(*) as count,
    ROUND(SUM(file_size) / 1024 / 1024, 2) as total_mb
FROM zuzn_cdn_usage_log
WHERE cdn_type = 'cdn'
  AND created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY resource_type
ORDER BY total_mb DESC;
```

## 문제 해결

### 이미지가 로딩되지 않음

1. **브라우저 콘솔 확인**
   ```
   F12 → Console 탭 → 에러 메시지 확인
   ```

2. **CDN fallback 동작 확인**
   ```javascript
   console.log(CdnFallback.getStats());
   ```

3. **네트워크 탭 확인**
   ```
   F12 → Network 탭 → 실패한 요청 확인
   ```

### 통계가 기록되지 않음

1. **데이터베이스 테이블 확인**
   ```sql
   SHOW TABLES LIKE 'zuzn_cdn_usage_log';
   ```

2. **API 엔드포인트 테스트**
   ```bash
   curl -X POST http://localhost:8000/api/v1/cdn/log \
     -H "Content-Type: application/json" \
     -d '{"url":"https://cdn.zuzunza.com/test.jpg","cdn_type":"cdn"}'
   ```

3. **로그 확인**
   ```bash
   tail -f /var/log/zuzunza/error.log
   ```

## 성능 최적화

### 1. 캐싱

프론트엔드에서 이미 성공한 URL은 재시도하지 않습니다.

### 2. 비동기 로깅

CDN 사용 로그는 비동기로 전송되며, 실패해도 사용자 경험에 영향을 주지 않습니다.

### 3. 인덱스 최적화

데이터베이스 테이블에 적절한 인덱스가 설정되어 있어 빠른 조회가 가능합니다.

## 보안 고려사항

1. **HTTPS 강제**: 모든 CDN URL은 HTTPS로 변환됩니다.
2. **길이 제한**: URL 길이가 512자로 제한되어 있어 SQL Injection 방지에 도움이 됩니다.
3. **IP 로깅**: 사용량 추적을 위해 IP 주소가 기록되지만, 개인정보는 별도로 저장되지 않습니다.

## 참고 자료

- **서비스 클래스**: `/srv/zuzunza_v4/service/cdn_service.py`
- **JavaScript 모듈**: `/srv/zuzunza_v4/static/js/cdn-fallback.js`
- **API 라우터**: `/srv/zuzunza_v4/api/v1/routers/cdn.py`
- **마이그레이션**: `/srv/zuzunza_v4/migrations/`

## 라이센스

이 시스템은 주전자 v4의 일부이며, 동일한 라이센스가 적용됩니다.

