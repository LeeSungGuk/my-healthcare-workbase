---
title: "Source - SRS v02 기반 개발 태스크 목록"
source: "../../raw/assets/SRS_v02_gpt_TASKS.md"
tags: [source, srs, engineering, task-breakdown]
last_updated: 2026-04-21
---

# SRS v02 기반 개발 태스크 목록

## 요약

SRS v02를 데이터 계약, API 계약, Mock, 보안, Phase A 기능, Phase B 센서·응급·리포트, 운영·NFR, 테스트 자동화로 분해한 개발 태스크 명세다. 에이전트 기반 개발 오케스트레이션을 위해 Task ID와 의존성 체인을 분리한다.

## 주요 에픽

- DATA: Enum, Tenant, Device, ElderUser, ConversationTurn, MemoryFact, SensorReading, EmergencyAlert, Report, AuditLog.
- CONTRACT: API 공통 계약, chat/reply, emotion analysis, proactive schedule, sensor ingest, emergency webhook, KPI report, OpenAPI 문서.
- SECURITY: 테넌트 인증, 데이터 접근 제어, RBAC, 감사 로그, PII 마스킹.
- Phase A: 대화 응답, 감정 분석, 선제 발화.
- Phase B: 센서 수집, 응급 알림, KPI 리포트.
- OPS/NFR: 비용, latency, 5xx, 가용성, 확장성, RTO/RPO, 암호화.
- TEST: 계약, 보안, 개인정보, chat, emotion, proactive, sensor, alert, report, performance, validation.

## 우선순위

- P0: DATA-001~004, CONTRACT-001~004, SEC-001~006
- P1: CHAT, EMO, PRO 및 관련 테스트
- P2: 개발자 포털, 운영 관측성
- P3: Phase B 센서·응급·리포트
- P4: 대규모 동시성, RTO/RPO, 고급 SLA 검증

## 연결 개념

- [SRS 구현 아키텍처](../concepts/srs-architecture.md)
- [MVP 범위와 로드맵](../concepts/mvp-roadmap.md)
