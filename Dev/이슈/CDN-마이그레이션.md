# CDN 시스템 마이그레이션 가이드

## 목적

기존의 하드코딩된 CDN URL 변환 로직을 통합된 CDN 서비스로 마이그레이션합니다.

## 변경 사항

### 1. 새로운 파일

```
service/cdn_service.py              # CDN 서비스 클래스
static/js/cdn-fallback.js           # 프론트엔드 자동 fallback
api/v1/routers/cdn.py               # CDN API 라우터
migrations/add_cdn_usage_log.sql    # DB 마이그레이션 SQL
migrations/run_migration.py         # 마이그레이션 스크립트
docs/CDN_FALLBACK_GUIDE.md          # 사용 가이드
docs/CDN_MIGRATION.md               # 이 파일
```

### 2. 수정된 파일

```
xp_services/thumbnail_service.py    # normalize_cdn_url 사용
routes/myflash.py                   # normalize_cdn_url 사용
lib/board_lib.py                    # normalize_cdn_url 사용
api/v1/routers/__init__.py          # CDN 라우터 등록
templates/basic/base.html           # cdn-fallback.js 추가
```

## 마이그레이션 절차

### 단계 1: 백업

```bash
# 데이터베이스 백업
mysqldump -u root -p ZUZUNZA5 > backup_$(date +%Y%m%d_%H%M%S).sql

# 소스 코드 백업 (선택사항)
cd /srv
tar -czf zuzunza_v4_backup_$(date +%Y%m%d_%H%M%S).tar.gz zuzunza_v4/
```

### 단계 2: 데이터베이스 마이그레이션

```bash
cd /srv/zuzunza_v4

# Python 스크립트로 실행 (권장)
python migrations/run_migration.py

# 또는 SQL 직접 실행
mysql -u root -p ZUZUNZA5 < migrations/add_cdn_usage_log.sql
```

**확인:**

```sql
mysql -u root -p ZUZUNZA5 -e "SHOW TABLES LIKE 'zuzn_cdn_usage_log';"
mysql -u root -p ZUZUNZA5 -e "DESCRIBE zuzn_cdn_usage_log;"
```

### 단계 3: 코드 업데이트

모든 변경사항이 이미 적용되어 있으므로, 추가 작업은 필요하지 않습니다.

### 단계 4: 서버 재시작

```bash
# Gunicorn 재시작
sudo systemctl restart gunicorn

# 또는
./start.sh
```

### 단계 5: 동작 확인

#### 1) API 엔드포인트 테스트

```bash
# URL 변환 테스트
curl -X POST http://localhost:8000/api/v1/cdn/convert \
  -H "Content-Type: application/json" \
  -d '{"url":"https://rv.zuzunza.com/zuzunza/data/file/image.jpg"}'

# 예상 응답:
# {
#   "primary": "https://data.zuzunza.com/file/image.jpg",
#   "fallback": "https://data.zuzunza.com/file/image.jpg",
#   "normalized": "https://data.zuzunza.com/file/image.jpg"
# }
```

#### 2) 로깅 테스트

```bash
# CDN 사용 로그 기록
curl -X POST http://localhost:8000/api/v1/cdn/log \
  -H "Content-Type: application/json" \
  -d '{"url":"https://cdn.zuzunza.com/test.jpg","cdn_type":"cdn","resource_type":"image"}'

# 예상 응답:
# {"success": true, "message": "CDN usage logged"}

# DB 확인
mysql -u root -p ZUZUNZA5 -e "SELECT * FROM zuzn_cdn_usage_log ORDER BY id DESC LIMIT 1;"
```

#### 3) 통계 조회 테스트

```bash
# 최근 7일 통계
curl http://localhost:8000/api/v1/cdn/stats?days=7
```

#### 4) 프론트엔드 테스트

1. 브라우저에서 사이트 접속
2. F12 → Console 탭 열기
3. 다음 명령어 실행:

```javascript
// CDN fallback 시스템이 로드되었는지 확인
console.log(typeof CdnFallback);  // "object"가 출력되어야 함

// 통계 확인
console.log(CdnFallback.getStats());
```

## 롤백 절차

문제가 발생한 경우 다음과 같이 롤백할 수 있습니다.

### 1. 코드 롤백

```bash
# Git 사용 시
git revert <commit-hash>

# 백업에서 복원
cd /srv
tar -xzf zuzunza_v4_backup_YYYYMMDD_HHMMSS.tar.gz
```

### 2. 데이터베이스 롤백

```bash
# 테이블만 삭제 (데이터 유지하고 싶은 경우 백업 먼저)
mysql -u root -p ZUZUNZA5 -e "DROP TABLE IF EXISTS zuzn_cdn_usage_log;"

# 전체 백업에서 복원
mysql -u root -p ZUZUNZA5 < backup_YYYYMMDD_HHMMSS.sql
```

### 3. 서버 재시작

```bash
sudo systemctl restart gunicorn
```

## 호환성

### 하위 호환성

- ✅ 기존 URL은 모두 정상 작동
- ✅ 기존 코드와의 호환성 유지
- ✅ 데이터베이스 스키마 추가만 있고 변경 없음

### 상위 호환성

- ✅ 향후 CDN 추가 시 쉽게 확장 가능
- ✅ 모듈식 구조로 유지보수 용이

## 성능 영향

### 긍정적 영향

1. **코드 중복 제거**: 여러 곳에 흩어진 URL 변환 로직이 하나로 통합
2. **캐싱 효율**: 프론트엔드에서 이미 시도한 URL은 재시도하지 않음
3. **비동기 로깅**: 사용자 경험에 영향 없이 백그라운드에서 처리

### 주의사항

1. **초기 로딩**: cdn-fallback.js 파일 추가 (~4KB)
2. **API 호출**: Fallback 발생 시 로깅 API 호출 (비동기, keepalive)
3. **데이터베이스**: 로그 테이블 크기 증가 (주기적 정리 권장)

## 로그 관리

### 로그 정리

```sql
-- 30일 이상 된 로그 삭제
DELETE FROM zuzn_cdn_usage_log 
WHERE created_at < DATE_SUB(NOW(), INTERVAL 30 DAY);

-- 또는 아카이브
CREATE TABLE zuzn_cdn_usage_log_archive LIKE zuzn_cdn_usage_log;

INSERT INTO zuzn_cdn_usage_log_archive
SELECT * FROM zuzn_cdn_usage_log
WHERE created_at < DATE_SUB(NOW(), INTERVAL 30 DAY);

DELETE FROM zuzn_cdn_usage_log 
WHERE created_at < DATE_SUB(NOW(), INTERVAL 30 DAY);
```

### Cron 설정

```bash
# 매월 1일 새벽 3시에 오래된 로그 정리
0 3 1 * * mysql -u root -p'password' ZUZUNZA5 -e "DELETE FROM zuzn_cdn_usage_log WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY);" >> /var/log/zuzunza/cdn_cleanup.log 2>&1
```

## FAQ

### Q1: 기존 이미지 URL은 어떻게 되나요?

**A:** 모든 기존 URL은 자동으로 새로운 형식으로 변환됩니다. 사용자나 개발자의 추가 작업이 필요 없습니다.

### Q2: cdn.zuzunza.com이 항상 사용되나요?

**A:** 아니요. rv.zuzunza.com이 기본이며, 로딩 실패 시에만 cdn.zuzunza.com으로 fallback됩니다.

### Q3: 로그가 너무 많이 쌓이면 어떻게 하나요?

**A:** 위의 "로그 관리" 섹션을 참고하여 주기적으로 정리하거나 아카이브하세요.

### Q4: API 호출이 실패하면 어떻게 되나요?

**A:** 로깅 API 호출은 비동기로 처리되며, 실패해도 사용자 경험에는 영향을 주지 않습니다. 이미지는 정상적으로 표시됩니다.

### Q5: 특정 URL만 fallback을 비활성화하고 싶어요.

**A:** CdnService 클래스를 상속받아 커스터마이징하거나, 특정 이미지에 data-cdn-fallback 속성을 제거하면 됩니다.

## 추가 자료

- [CDN Fallback Guide](CDN_FALLBACK_GUIDE.md) - 상세 사용 가이드
- [API Documentation](../api/docs) - API 명세서
- [서비스 코드](../service/cdn_service.py) - CDN 서비스 구현

