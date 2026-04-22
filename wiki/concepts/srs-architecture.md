---
title: "SRS 구현 아키텍처"
tags: [concept, srs, engineering, architecture]
last_updated: 2026-04-21
---

# SRS 구현 아키텍처

## 핵심

SRS v02의 구현은 데이터 계약과 API 계약을 먼저 고정하고, 그 위에 Phase A 대화·감정·선제발화와 Phase B 센서·응급·리포트를 얹는 구조다. 보안·개인정보·감사 로그는 후속 기능이 아니라 P0 기반이다.

## 데이터 계층

- Tenant, ApiCredential, Device, ElderUser
- ConversationTurn, MemoryFact, EmotionAnalysis
- ProactiveScheduleRequest
- SensorReading
- EmergencyAlert, Report, AuditLog

## API 계층

- `POST /api/v1/chat/reply`
- `POST /api/v1/analyze/emotion`
- `POST /api/v1/schedule/proactive`
- `POST /api/v2/sensor/ingest`
- `/api/v2/alert/emergency` webhook
- `GET /api/v2/report/kpi`
- OpenAPI 개발자 문서

## 우선순위

- P0: DATA, CONTRACT, SEC, PII
- P1: CHAT, EMO, PRO
- P2: 개발자 포털과 운영 관측성
- P3: SENSOR, ALERT, REPORT
- P4: 대규모 부하, RTO/RPO, 고급 SLA

## 추가로 분리된 핵심 태스크

- CONTRACT-011: 공통 오류 응답 계약
- DEVREL-001: 샘플 코드 작성·검증
- MEM-001: MemoryFact 추출·저장
- AUDIT-001: 통합 감사 로그
- VALDATA-001: 100개 가상 페르소나 검증 데이터셋

## 주요 출처

- [SRS 태스크 목록](../sources/17-srs-task-list.md)
- [SRS 추가 Issue](../sources/18-srs-missing-issues.md)
