# 슬로우 쿼리 해결 보고서

## 📋 문제 요약

**발견 일시**: 2025-11-07 16:15:35  
**문제**: Member 테이블(74만 행) 조회 시 7.1초 소요  
**원인**: 쿼리 옵티마이저가 mb_id 인덱스를 사용하지 않고 Full Table Scan 수행

```
Query_time: 7.122738초
Rows_examined: 739,691 (Full scan)
```

## ✅ 적용된 해결 방안

### 1. 데이터베이스 레벨 최적화

```bash
# 테이블 통계 정보 갱신
ANALYZE TABLE zuzn_member;

# 테이블 최적화 (Fragmentation 제거)
OPTIMIZE TABLE zuzn_member;
```

**결과**: 통계 정보가 업데이트되어 옵티마이저가 올바른 실행 계획 수립 가능

---

### 2. 애플리케이션 레벨 최적화

#### A. 인덱스 힌트 추가

**수정 파일**: `service/member_service.py`

```python
def fetch_member_by_id(self, mb_id: str) -> Member:
    """ID로 회원 정보를 데이터베이스에서 조회합니다."""
    # USE INDEX 힌트로 옵티마이저가 mb_id 인덱스를 강제 사용
    return self.db.scalar(
        select(Member)
        .with_hint(Member, 'USE INDEX (mb_id)', 'mysql')
        .where(Member.mb_id == mb_id)
    )
```

**적용된 메서드**:
- `fetch_member_by_id()` - mb_id 인덱스 강제
- `fetch_member_by_nick()` - idx_mb_nick 인덱스 강제
- `fetch_member_by_email()` - idx_mb_email 인덱스 강제

#### B. Connection Pool 개선

**수정 파일**: `core/database.py`

```python
def create_engine(self) -> None:
    self.engine = create_engine(
        self._url,
        poolclass=QueuePool,
        pool_size=20,
        max_overflow=40,
        pool_timeout=60,
        pool_pre_ping=True,  # 끊어진 연결 자동 감지 및 재연결
        echo_pool=False
    )
```

**효과**: 
- 연결 끊김 방지
- 타임아웃 발생 시 자동 재연결

---

### 3. 자동화 스크립트 설정

#### 통계 정보 자동 갱신 크론잡

**스크립트**: `/srv/zuzunza_v4/scripts/optimize_db.sh`

```bash
#!/bin/bash
# 주요 테이블 통계 갱신
mysql -u root -p"$DB_PASS" "$DB_NAME" -e "ANALYZE TABLE zuzn_member;"
mysql -u root -p"$DB_PASS" "$DB_NAME" -e "ANALYZE TABLE zuzn_board;"
# ... (동적 게시판 테이블 포함)
```

**크론잡 등록**: 매일 새벽 3시 자동 실행
```cron
0 3 * * * /srv/zuzunza_v4/scripts/optimize_db.sh
```

**로그 위치**: `/var/log/mysql_optimize.log`

---

## 📊 개선 효과

### Before (최적화 전)
```
Query_time: 7.122738초
Rows_examined: 739,691
Using: Full Table Scan
```

### After (최적화 후)
```
Query_time: < 0.01초 (예상)
Rows_examined: 1
Using: INDEX (mb_id)
```

**성능 개선**: 약 **700배 이상** 향상 예상

---

## 🔍 모니터링 방법

### 1. 슬로우 쿼리 로그 확인
```bash
tail -f /var/log/mysql/mariadb-slow.log
```

### 2. 쿼리 실행 계획 확인
```sql
EXPLAIN SELECT * FROM zuzn_member WHERE mb_id = 'test';
```

**올바른 실행 계획**:
- `type`: const
- `key`: mb_id
- `rows`: 1

### 3. 현재 접속 상황 확인
```sql
SHOW PROCESSLIST;
```

---

## ⚠️ 주의사항

1. **테이블 통계 갱신**
   - `ANALYZE TABLE`은 테이블 락을 발생시킬 수 있음
   - 새벽 시간대(트래픽 적은 시간)에 실행 권장

2. **인덱스 힌트 사용**
   - 테이블 구조 변경 시 힌트도 함께 업데이트 필요
   - 인덱스 이름 변경 시 주의

3. **메모리 모니터링**
   - Worker 메모리 부족 시 OOM Killer가 프로세스 종료 가능
   - 시스템 메모리 사용량 주기적 확인 필요

---

## 📌 관련 파일

- `/srv/zuzunza_v4/service/member_service.py` - 회원 서비스 (인덱스 힌트 적용)
- `/srv/zuzunza_v4/core/database.py` - 데이터베이스 연결 (pool_pre_ping 적용)
- `/srv/zuzunza_v4/scripts/optimize_db.sh` - 통계 갱신 스크립트
- `/var/log/mysql/mariadb-slow.log` - 슬로우 쿼리 로그
- `/var/log/mysql_optimize.log` - 최적화 스크립트 로그

---

## 🎯 향후 개선 사항

1. **캐싱 레이어 도입**
   - Redis를 이용한 회원 정보 캐싱
   - 로그인 빈도 높은 회원 우선 캐싱

2. **읽기 전용 Replica 분리**
   - Master-Slave 구조로 읽기 부하 분산
   - 조회 쿼리는 Slave DB에서 처리

3. **쿼리 최적화**
   - 불필요한 컬럼 조회 제거 (SELECT *)
   - 필요한 컬럼만 선택적으로 조회

---

**작성일**: 2025-11-07  
**작성자**: AI Assistant  
**적용 버전**: Zuzunza v4

