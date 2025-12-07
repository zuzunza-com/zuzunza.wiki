# CDN 동시 업로드 가이드

## 개요

파일 업로드 시 Primary Storage (rv.zuzunza.com - MinIO)와 CDN (cdn.zuzunza.com - Cloudflare R2)에 동시에 업로드하는 시스템입니다.

### 주요 기능

1. **동시 업로드**: 파일을 업로드하면 Primary와 CDN에 모두 자동 저장
2. **Fallback 지원**: CDN 업로드 실패해도 Primary 업로드는 정상 완료
3. **동시 삭제**: 파일 삭제 시 Primary와 CDN에서 모두 삭제
4. **선택적 활성화**: 환경변수로 CDN 동시 업로드 기능 제어

## 아키텍처

```
┌─────────────────────┐
│   파일 업로드       │
└─────────┬───────────┘
          │
          ├─ 1. Primary Storage (MinIO)
          │    └─ rv.zuzunza.com/zuzunza/*
          │
          └─ 2. CDN Storage (Cloudflare R2)
               └─ cdn.zuzunza.com/*
```

## 환경 변수 설정

### 1. .env 파일 수정

```bash
# Primary Storage (MinIO) - 기존 설정
S3_ENABLED = "True"
S3_BUCKET_NAME = "zuzunza"
S3_ENDPOINT_URL = "http://218.145.31.8:9000"
S3_ACCESS_KEY_ID = "admin"
S3_SECRET_ACCESS_KEY = "so0ptmzb0pf"
S3_REGION_NAME = "us-east-1"
S3_USE_SSL = "False"
S3_ADDRESSING_STYLE = "path"
S3_PUBLIC_URL_PREFIX = "https://rv.zuzunza.com/zuzunza"

# CDN Storage (Cloudflare R2) - 새로 추가
CDN_ENABLED = "True"
CDN_BUCKET_NAME = "zuzunza-cdn"
CDN_ENDPOINT_URL = "https://<account-id>.r2.cloudflarestorage.com"
CDN_ACCESS_KEY_ID = "<R2_ACCESS_KEY_ID>"
CDN_SECRET_ACCESS_KEY = "<R2_SECRET_ACCESS_KEY>"
CDN_REGION_NAME = "auto"
CDN_PUBLIC_URL_PREFIX = "https://cdn.zuzunza.com"
CDN_SYNC_UPLOAD = "True"
```

### 2. Cloudflare R2 설정

#### 2.1. R2 버킷 생성

1. Cloudflare 대시보드 접속
2. R2 → "Create bucket" 클릭
3. 버킷 이름 입력: `zuzunza-cdn`
4. 생성 완료

#### 2.2. API 토큰 생성

1. R2 → "Manage R2 API Tokens" 클릭
2. "Create API token" 클릭
3. 권한 설정:
   - **Read & Write**: 선택
   - **Bucket**: `zuzunza-cdn` 선택
4. API 토큰 복사 (한 번만 표시됨!)

#### 2.3. 공개 URL 설정

1. 버킷 → "Settings" → "Public Access"
2. Custom Domain 추가: `cdn.zuzunza.com`
3. DNS 설정:
   ```
   Type: CNAME
   Name: cdn
   Target: <bucket-id>.r2.cloudflarestorage.com
   ```

### 3. 환경변수 예시 (실제 값으로 변경)

```bash
CDN_ENDPOINT_URL = "https://abc123def456.r2.cloudflarestorage.com"
CDN_ACCESS_KEY_ID = "1234567890abcdef"
CDN_SECRET_ACCESS_KEY = "abcdef1234567890abcdef1234567890"
```

## 사용 방법

### 파일 업로드

파일 업로드는 자동으로 Primary와 CDN에 모두 저장됩니다.

```python
# BoardFileService가 자동으로 처리
file_service = BoardFileService(request, db)
await file_service.save_file(directory_path, filename, file)

# 결과:
# - Primary: rv.zuzunza.com/zuzunza/file/board/image.jpg
# - CDN: cdn.zuzunza.com/file/board/image.jpg
```

### 파일 삭제

파일 삭제도 자동으로 Primary와 CDN에서 모두 삭제됩니다.

```python
file_service.remove_file(object_key)

# 결과:
# - Primary에서 삭제됨
# - CDN에서도 삭제됨
```

### 기존 파일 CDN 동기화

이미 업로드된 파일을 CDN으로 복사하고 싶을 때:

```python
from service.cdn_r2_service import get_cdn_r2_service

cdn_service = get_cdn_r2_service()

# Primary Storage의 파일 URL
primary_url = "https://rv.zuzunza.com/zuzunza/file/board/image.jpg"
object_key = "file/board/image.jpg"

# CDN으로 동기화
await cdn_service.sync_from_primary(object_key, primary_url)
```

## 동작 방식

### 업로드 플로우

```
1. 사용자가 파일 업로드
   ↓
2. BoardFileService.save_file() 호출
   ↓
3. Primary Storage (MinIO)에 업로드
   ├─ 성공 → 4번으로
   └─ 실패 → 에러 반환, 종료
   ↓
4. CDN_SYNC_UPLOAD 확인
   ├─ True → 5번으로
   └─ False → 7번으로
   ↓
5. CDN R2에 업로드 (비동기)
   ├─ 성공 → 로그 기록
   └─ 실패 → 경고 로그만 기록
   ↓
6. CDN 사용량 로그 기록 (선택사항)
   ↓
7. object_key 반환 (완료)
```

### 삭제 플로우

```
1. 사용자가 파일 삭제 요청
   ↓
2. BoardFileService.remove_file() 호출
   ↓
3. Primary Storage에서 삭제
   ├─ 성공 → 4번으로
   └─ 실패 → 에러 로그, 종료
   ↓
4. CDN R2에서도 삭제 (비동기)
   ├─ 성공 → 로그 기록
   └─ 실패 → 경고 로그만 기록
   ↓
5. 완료
```

## 설정 옵션

### CDN_ENABLED

- **True**: CDN R2 서비스 활성화
- **False**: CDN R2 서비스 비활성화 (Primary만 사용)

### CDN_SYNC_UPLOAD

- **True**: 파일 업로드 시 CDN에도 동시 업로드
- **False**: CDN 업로드하지 않음 (수동 동기화만 가능)

## 모니터링

### 업로드 로그 확인

```bash
# 로그 파일 확인
tail -f /var/log/zuzunza/app.log | grep "CDN R2"

# 성공 로그
[INFO] File saved to Primary S3: file/board/image.jpg
[INFO] File also saved to CDN R2: file/board/image.jpg

# 실패 로그 (Primary 성공 시)
[INFO] File saved to Primary S3: file/board/image.jpg
[WARNING] Failed to save file to CDN R2 (non-critical): file/board/image.jpg
```

### CDN 사용량 확인

```python
# API 엔드포인트로 확인
GET /api/v1/cdn/stats?days=7

# 응답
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

### 데이터베이스 확인

```sql
-- CDN 업로드 통계
SELECT 
    DATE(created_at) as date,
    COUNT(*) as upload_count,
    ROUND(SUM(file_size) / 1024 / 1024, 2) as total_mb
FROM zuzn_cdn_usage_log
WHERE cdn_type = 'cdn'
  AND resource_type = 'upload'
  AND created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY DATE(created_at)
ORDER BY date DESC;
```

## 문제 해결

### CDN 업로드가 실패함

**증상**: Primary 업로드는 성공하지만 CDN 업로드 실패 로그

**해결 방법**:

1. **R2 자격증명 확인**
   ```bash
   # .env 파일 확인
   cat .env | grep CDN_
   ```

2. **네트워크 연결 테스트**
   ```bash
   curl -I https://<account-id>.r2.cloudflarestorage.com
   ```

3. **R2 버킷 권한 확인**
   - Cloudflare 대시보드에서 API 토큰 권한 재확인
   - Read & Write 권한이 있는지 확인

4. **로그 확인**
   ```bash
   tail -f /var/log/zuzunza/error.log | grep "CDN R2"
   ```

### Primary는 실패하고 CDN만 성공함

**증상**: Primary 업로드 실패, 전체 업로드 실패

**원인**: Primary 업로드가 먼저 실행되고 실패하면 CDN 업로드는 시도하지 않음

**해결 방법**:

1. **Primary Storage (MinIO) 확인**
   ```bash
   curl -I http://218.145.31.8:9000
   ```

2. **S3 설정 확인**
   ```bash
   cat .env | grep S3_
   ```

### 파일이 Primary에만 있고 CDN에는 없음

**증상**: 기존 파일이 CDN에 없어서 fallback이 작동하지 않음

**해결 방법**: 기존 파일을 CDN으로 동기화

```python
# 일괄 동기화 스크립트 실행
python scripts/sync_to_cdn.py
```

## 일괄 동기화 스크립트

기존 파일을 CDN으로 일괄 동기화하는 스크립트:

```python
# scripts/sync_to_cdn.py
import asyncio
from service.cdn_r2_service import get_cdn_r2_service
from service.r2_service import get_s3_service

async def sync_all_files():
    """Primary Storage의 모든 파일을 CDN으로 동기화"""
    s3_service = get_s3_service()
    cdn_service = get_cdn_r2_service()
    
    if not cdn_service.is_enabled():
        print("CDN service is not enabled")
        return
    
    # S3 버킷의 모든 객체 나열
    objects = s3_service.s3_client.list_objects_v2(
        Bucket=s3_service.bucket_name
    )
    
    if 'Contents' not in objects:
        print("No files to sync")
        return
    
    total = len(objects['Contents'])
    success = 0
    failed = 0
    
    for i, obj in enumerate(objects['Contents']):
        object_key = obj['Key']
        primary_url = s3_service.get_public_url(object_key)
        
        print(f"[{i+1}/{total}] Syncing {object_key}...")
        
        result = await cdn_service.sync_from_primary(object_key, primary_url)
        if result:
            success += 1
        else:
            failed += 1
    
    print(f"\nSync completed: {success} success, {failed} failed")

if __name__ == "__main__":
    asyncio.run(sync_all_files())
```

실행:

```bash
python scripts/sync_to_cdn.py
```

## 비용 고려사항

### Cloudflare R2 요금

- **저장 용량**: $0.015 / GB / 월
- **Class A 작업** (업로드): $4.50 / 백만 요청
- **Class B 작업** (다운로드): $0.36 / 백만 요청
- **무료 전송량**: 10GB / 월

### 비용 절감 팁

1. **CDN_SYNC_UPLOAD 선택적 활성화**
   - 자주 접근하는 파일만 CDN에 업로드
   - 나머지는 필요 시 수동 동기화

2. **오래된 파일 정리**
   ```sql
   -- 90일 이상 접근하지 않은 파일 삭제
   DELETE FROM zuzn_cdn_usage_log 
   WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY);
   ```

3. **압축 사용**
   - 이미지는 WebP 변환
   - 동영상은 적절한 코덱 사용

## 보안 고려사항

1. **API 키 보안**
   - .env 파일 권한: 600
   - Git에 절대 커밋하지 않음

2. **버킷 권한**
   - 최소 권한 원칙 적용
   - 필요한 작업만 허용

3. **공개 URL**
   - HTTPS 강제 사용
   - CORS 정책 설정

## 참고 자료

- [Cloudflare R2 문서](https://developers.cloudflare.com/r2/)
- [boto3 S3 문서](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html)
- [CDN Fallback 가이드](CDN_FALLBACK_GUIDE.md)
- [CDN 마이그레이션 가이드](CDN_MIGRATION.md)

