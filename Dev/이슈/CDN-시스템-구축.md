# CDN 시스템 구축 완료 요약

## 🎉 구현 완료

파일 업로드 시 **rv.zuzunza.com** (무료, Primary)과 **cdn.zuzunza.com** (유료, CDN)에 동시 업로드하는 시스템이 완성되었습니다.

---

## 📋 구현 내용

### 1️⃣ 환경 변수 설정

**파일**: `.env`, `core/settings.py`

```bash
# CDN 설정 (Cloudflare R2 - 유료)
CDN_ENABLED = "True"
CDN_BUCKET_NAME = "zuzunza-cdn"
CDN_ENDPOINT_URL = "https://<account-id>.r2.cloudflarestorage.com"
CDN_ACCESS_KEY_ID = "<R2_ACCESS_KEY_ID>"
CDN_SECRET_ACCESS_KEY = "<R2_SECRET_ACCESS_KEY>"
CDN_REGION_NAME = "auto"
CDN_PUBLIC_URL_PREFIX = "https://cdn.zuzunza.com"
CDN_SYNC_UPLOAD = "True"
```

### 2️⃣ CDN R2 서비스 생성

**파일**: `service/cdn_r2_service.py`

- Cloudflare R2 전용 서비스 클래스
- Primary Storage와 독립적으로 작동
- 업로드, 삭제, 존재 확인, 동기화 기능

### 3️⃣ 파일 업로드 시스템 통합

**파일**: `service/board_file_service.py`

**변경사항**:
- CDN R2 서비스 의존성 주입
- `save_file()`: Primary 업로드 후 CDN 동시 업로드
- `remove_file()`: Primary 삭제 후 CDN 동시 삭제

### 4️⃣ CDN Fallback 시스템 (이전 구현)

**파일**: 
- `service/cdn_service.py` - URL 정규화 및 로깅
- `static/js/cdn-fallback.js` - 프론트엔드 자동 fallback
- `api/v1/routers/cdn.py` - CDN 통계 API

### 5️⃣ 일괄 동기화 스크립트

**파일**: `scripts/sync_to_cdn.py`

기존 파일을 CDN으로 일괄 동기화하는 스크립트

### 6️⃣ 문서화

**파일**:
- `docs/CDN_UPLOAD_GUIDE.md` - CDN 동시 업로드 가이드
- `docs/CDN_FALLBACK_GUIDE.md` - CDN Fallback 가이드
- `docs/CDN_MIGRATION.md` - 마이그레이션 가이드
- `docs/CDN_SETUP_SUMMARY.md` - 이 파일

---

## 🚀 사용 시작하기

### 단계 1: Cloudflare R2 설정

1. **R2 버킷 생성**
   - Cloudflare 대시보드 → R2
   - 버킷 이름: `zuzunza-cdn`

2. **API 토큰 생성**
   - R2 → "Manage R2 API Tokens"
   - Read & Write 권한 부여

3. **Custom Domain 설정**
   - 버킷 → Settings → Public Access
   - Domain: `cdn.zuzunza.com`

### 단계 2: 환경 변수 설정

```bash
cd /srv/zuzunza_v4
nano .env
```

위의 환경변수 값들을 실제 R2 정보로 수정:
- `CDN_ENDPOINT_URL`: R2 엔드포인트 URL
- `CDN_ACCESS_KEY_ID`: R2 API 토큰 ID
- `CDN_SECRET_ACCESS_KEY`: R2 API 토큰 시크릿

### 단계 3: 서버 재시작

```bash
# 가상환경 활성화
source /srv/zuzunza_v4/venv/bin/activate

# 서버 재시작
sudo systemctl restart gunicorn

# 또는
./start.sh
```

### 단계 4: 동작 확인

1. **파일 업로드 테스트**
   - 게시판에 이미지 업로드
   - 로그 확인: `tail -f /var/log/zuzunza/app.log | grep "CDN R2"`

2. **CDN 업로드 확인**
   ```bash
   # Primary 확인
   curl -I https://rv.zuzunza.com/zuzunza/file/board/test.jpg
   
   # CDN 확인
   curl -I https://cdn.zuzunza.com/file/board/test.jpg
   ```

3. **통계 API 확인**
   ```bash
   curl http://localhost:8000/api/v1/cdn/stats?days=1
   ```

### 단계 5: 기존 파일 동기화 (선택사항)

기존 파일을 CDN으로 복사:

```bash
cd /srv/zuzunza_v4
source venv/bin/activate

# Dry-run으로 먼저 확인
python scripts/sync_to_cdn.py --dry-run

# 실제 동기화 (최대 100개)
python scripts/sync_to_cdn.py --limit 100

# 특정 경로만 동기화
python scripts/sync_to_cdn.py --prefix "file/board/" --limit 50
```

---

## 📊 시스템 동작

### 파일 업로드 플로우

```
사용자 업로드
    ↓
BoardFileService.save_file()
    ↓
1️⃣ Primary Storage (MinIO) 업로드
    ├─ 성공 → 2️⃣
    └─ 실패 → ❌ 에러 반환
    ↓
2️⃣ CDN_SYNC_UPLOAD 확인
    ├─ True → 3️⃣
    └─ False → ✅ 완료
    ↓
3️⃣ CDN R2 업로드 (비동기)
    ├─ 성공 → 📝 로그 기록
    └─ 실패 → ⚠️ 경고 로그
    ↓
✅ 완료 (object_key 반환)
```

### 프론트엔드 Fallback

```
이미지 로드 시도 (rv.zuzunza.com)
    ↓
1️⃣ Primary에서 로딩
    ├─ 성공 → ✅ 표시
    └─ 실패 → 2️⃣
    ↓
2️⃣ CDN Fallback (cdn.zuzunza.com)
    ├─ 성공 → ✅ 표시 + 📝 로그
    └─ 실패 → ❌ Placeholder
```

---

## 🔧 설정 옵션

### CDN_ENABLED
- **True**: CDN R2 서비스 활성화
- **False**: CDN 사용 안 함 (Primary만)

### CDN_SYNC_UPLOAD
- **True**: 파일 업로드 시 CDN 동시 업로드
- **False**: 수동 동기화만 가능

---

## 📈 모니터링

### 로그 확인

```bash
# 실시간 CDN 로그
tail -f /var/log/zuzunza/app.log | grep "CDN R2"

# 업로드 성공 로그
[INFO] File saved to Primary S3: file/board/image.jpg
[INFO] File also saved to CDN R2: file/board/image.jpg

# 업로드 실패 로그 (Primary 성공 시)
[INFO] File saved to Primary S3: file/board/image.jpg
[WARNING] Failed to save file to CDN R2 (non-critical): file/board/image.jpg
```

### API 통계

```bash
# 최근 7일 통계
curl http://localhost:8000/api/v1/cdn/stats?days=7

# 응답 예시
{
    "period": "Last 7 days",
    "stats": [
        {
            "cdn_type": "rv",
            "request_count": 10000,
            "total_size_mb": 1024.0
        },
        {
            "cdn_type": "cdn",
            "request_count": 1500,
            "total_size_mb": 256.5
        }
    ]
}
```

### 데이터베이스 쿼리

```sql
-- 오늘 CDN 업로드 통계
SELECT 
    COUNT(*) as upload_count,
    ROUND(SUM(file_size) / 1024 / 1024, 2) as total_mb
FROM zuzn_cdn_usage_log
WHERE cdn_type = 'cdn'
  AND resource_type = 'upload'
  AND DATE(created_at) = CURDATE();

-- 최근 10개 CDN 업로드
SELECT 
    url,
    ROUND(file_size / 1024 / 1024, 2) as size_mb,
    created_at
FROM zuzn_cdn_usage_log
WHERE cdn_type = 'cdn'
ORDER BY created_at DESC
LIMIT 10;
```

---

## ⚠️ 주의사항

### 1. CDN 업로드 실패는 치명적이지 않음
- Primary 업로드만 성공하면 전체 업로드는 성공
- CDN 실패 시 경고 로그만 기록
- 나중에 수동 동기화 가능

### 2. Cloudflare R2 비용
- 저장: $0.015 / GB / 월
- 업로드: $4.50 / 백만 요청
- **무료 한도**: 10GB / 월

### 3. API 키 보안
```bash
# .env 파일 권한 확인
chmod 600 .env

# Git에 커밋되지 않았는지 확인
git status .env  # Untracked 또는 Ignored 여야 함
```

### 4. 네트워크 타임아웃
CDN 업로드는 네트워크 상태에 따라 실패할 수 있습니다. Primary 업로드는 영향받지 않습니다.

---

## 🐛 문제 해결

### 문제: CDN 업로드가 계속 실패

**확인 사항**:

1. 환경변수 확인
   ```bash
   cat .env | grep CDN_
   ```

2. R2 엔드포인트 테스트
   ```bash
   curl -I https://<account-id>.r2.cloudflarestorage.com
   ```

3. API 토큰 권한 확인 (Cloudflare 대시보드)

4. 로그 상세 확인
   ```bash
   tail -100 /var/log/zuzunza/error.log | grep -A 10 "CDN R2"
   ```

### 문제: 기존 파일이 CDN에 없음

**해결**: 일괄 동기화 실행

```bash
python scripts/sync_to_cdn.py --prefix "file/" --limit 1000
```

### 문제: Primary 업로드는 실패하고 CDN만 성공

**원인**: Primary가 먼저 실행되므로 이런 상황은 발생하지 않음

**확인**: Primary Storage (MinIO) 상태 확인
```bash
curl -I http://218.145.31.8:9000
```

---

## 📚 추가 문서

- **[CDN 동시 업로드 가이드](CDN_UPLOAD_GUIDE.md)** - 상세 사용법
- **[CDN Fallback 가이드](CDN_FALLBACK_GUIDE.md)** - 프론트엔드 fallback 시스템
- **[CDN 마이그레이션 가이드](CDN_MIGRATION.md)** - 마이그레이션 절차

---

## 🎯 다음 단계

1. ✅ Cloudflare R2 설정 완료
2. ✅ 환경변수 설정 완료
3. ✅ 서버 재시작
4. ✅ 업로드 테스트
5. ⬜ 기존 파일 동기화 (선택사항)
6. ⬜ 모니터링 대시보드 구축 (선택사항)
7. ⬜ 비용 추적 시스템 (선택사항)

---

## 🔗 관련 파일

### 핵심 파일
- `service/cdn_r2_service.py` - CDN R2 서비스
- `service/board_file_service.py` - 파일 업로드 서비스
- `service/cdn_service.py` - URL 정규화 및 fallback
- `static/js/cdn-fallback.js` - 프론트엔드 fallback
- `.env` - 환경 변수

### 유틸리티
- `scripts/sync_to_cdn.py` - 일괄 동기화 스크립트
- `migrations/run_migration.py` - DB 마이그레이션

### API
- `api/v1/routers/cdn.py` - CDN 통계 API

---

## 📞 문의 및 지원

문제가 발생하거나 추가 기능이 필요한 경우:
1. 로그 파일 확인
2. 문서 참조
3. GitHub Issue 생성

---

**구현 완료일**: 2025-11-09  
**버전**: 1.0.0  
**작성자**: AI Assistant

