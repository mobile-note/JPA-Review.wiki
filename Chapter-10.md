# 10장. 객체지향 쿼리언어
## 가. 쿼리언어 작성 요구사항
<aside>
💡 본인의 객체 모델을 참고하여 이하의 두 가지 요구사항을 만족하는 JPQL or QueryDSL을 작성하시오

</aside>

### 1) 특정 회의 관련자 조회
- 추가설명: 특정 회의의 참석 인원과 참조 인원에 대해 조회할 수 있다
- 입력: 회의 ID(필수) and 관련자 유형(선택)
- 출력: 참석 인원 엔티티 컬렉션 or 참조 인원 엔티티 컬렉션

### 2) 특정일에 예약된 모든 회의에 대한 핵심 정보 조회
- 입력: 예약일자(필수)
- 출력: 회의 ID and 회의 제목 and 예약 날짜 and 회의 장소

## 나. 쿼리 by 만진님
### 1) 특정 회의 관련자 조회 쿼리
```SQL
select mm from MeetingMember mm
	inner join mm.meeting m
	on m.id = :meetingId
where mm.dtype = :memberType
```
### 2) 특정일에 예약된 모든 회의에 대한 핵심 정보 조회 쿼리
```SQL
select b.bookingDateTime, m from BookingInTime b
			inner join b.meeting m
		        join fetch m.places
where b.bookingDateTime between :startDateTime and :endDateTime
```
## 다. 쿼리 by 성우님
### 1) 특정 회의 관련자 조회 쿼리
```SQL
select mm from MeetingMember mm
   inner join mm.meeting m
   on.m.id = mm.meetingId
where m.meetingId = :meetingId  
```
### 2) 특정일에 예약된 모든 회의에 대한 핵심 정보 조회 쿼리
```SQL
select m from Meeting m
  inner join m.meetingHistory mh
  on m.id = mh.meetingId
where DATE_FORMAT(m.startDate,'%Y%m%d') = :meetingByDate
```
## 라. 쿼리 by 재우님
### 1) 특정 회의 관련자 조회 쿼리

```SQL
SELECT r FROM Reservation r
   INNER JOIN r.Attendees a
WHERE a.reservationId = :reservationId
```
### 2) 특정일에 예약된 모든 회의에 대한 핵심 정보 조회 쿼리
```SQL
SELECT r FROM Reservation r
    INNER JOIN r.ReservationOffice ro
WHERE DATE_FORMAT(r.startDate,'%Y%m%d') > :startDate AND DATE_FORMAT(r.endDate,'%Y%m%d') < :endDate
```
