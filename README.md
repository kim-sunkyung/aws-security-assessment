# AWS 클라우드 환경 정보시스템 보안 진단 및 Veritas 보안 솔루션 적용

> 은행의 AWS 클라우드 환경을 가정하고 보안 설정 구성, 웹 공격·방어 테스트, 보안 진단 체크리스트 점검, Veritas 기반 이메일 유출 탐지까지 수행한 4인 팀 프로젝트입니다.

## English Summary

This is a four-person team project from an IT training program. We built an AWS environment for **A bank** (a hypothetical case) with Terraform, hardened it with Security Groups, Network ACLs, and AWS WAF, and verified the defenses by running web attacks (SQL Injection, XSS, OS Command Injection, Path Traversal) against the intentionally vulnerable bWAPP application. We then assessed the environment against a security checklist covering account management, resource management, and operations management. Finally, we deployed Veritas solutions (Enterprise Vault, Merge1) on an Active Directory environment and detected an internal document leak through email.

I served as **team leader**. In addition to my own tasks (AWS WAF for the head office, IAM account-management assessment, SQL Injection test, and Veritas email security), I reviewed the whole project, identified gaps in the team's deliverables, and filled them in.

**Keywords:** AWS, Terraform, WAF, Security Group, NACL, IAM, CloudTrail, VPC Flow Logs, bWAPP, OWASP, Veritas, Enterprise Vault, Merge1, Active Directory

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 프로젝트명 | 클라우드 인프라 기반 정보시스템 보안 진단 프로젝트 |
| 주제 | 은행 AWS 클라우드 환경 정보시스템 보안 진단 및 Veritas 보안 솔루션 |
| 유형 | IT 교육과정 팀 프로젝트 (4인) |
| 기간 | 2026.12.01 ~ 2026.12.24 |
| 내 역할 | 팀장 |

이전에 진행한 Terraform 프로젝트로 구축한 AWS 인프라를 바탕으로 보안을 강화하고, 실제 웹 공격에 대한 방어 효과를 확인한 뒤, 보안 진단 체크리스트로 환경 전반을 점검했습니다. 이어서 Veritas 솔루션을 직접 구축해 이메일을 통한 내부 문서 유출을 탐지하는 시나리오까지 확장했습니다.

## 프로젝트 목표

- 보안 그룹, 네트워크 ACL, AWS WAF 설정으로 AWS 환경의 접근 통제 체계를 구축합니다.
- 취약한 웹 애플리케이션에 실제 공격을 수행하고, 방어 수단이 효과가 있는지 검증합니다.
- 체크리스트를 기준으로 계정, 리소스, 운영 전반의 보안 상태를 점검하고 개선합니다.
- Veritas 솔루션으로 이메일 아카이빙과 정보 유출 탐지 환경을 구축합니다.

## 환경 구성

본사와 지사로 나뉜 AWS 하이브리드 클라우드 환경을 Terraform으로 구축했습니다. 외부 접속을 받는 Public 영역과 내부 자원을 두는 Private 영역을 나누고, 앞단에 ALB와 WAF를 두어 웹 트래픽을 검사하도록 구성했습니다.

## 사용 기술 및 도구

| 구분 | 도구 | 용도 |
|------|------|------|
| 클라우드 | AWS (EC2, ALB, VPC, WAF, IAM, S3, RDS, CloudWatch, CloudTrail) | 인프라 및 보안 설정 |
| 인프라 자동화 | Terraform v1.12.2, Sublime Text | `.tf` 파일 작성 및 환경 구축 |
| 접속·작업 | PuTTY 0.79, MobaXterm 32.6.4, Windows CMD | SSH 원격 접속, 명령어 실행 |
| 문서화 | draw.io | 구성도 작성 |
| 공격 테스트 대상 | bWAPP v2.2 (PHP 기반) | 웹 취약점 실습 |
| Veritas 솔루션 | Enterprise Vault 15.2.0, Merge1 7.0.2203 | 이메일 아카이빙, 데이터 수집 |
| 기반 시스템 | Windows Server 2022 (Active Directory, DNS), MSSQL 2022 | 도메인 환경 및 DB |

## 수행 내용

### 1. 네트워크 접근 통제 구성 (보안 그룹, NACL)

Public과 Private 보안 그룹의 인바운드 규칙을 점검하고, PuTTY로 SSH와 웹 접속이 의도대로 되는지 확인했습니다. 네트워크 ACL은 Stateless라서 인바운드와 아웃바운드 규칙을 각각 열어야 한다는 점을 반영해 규칙을 추가하고 서브넷에 연결했습니다.

### 2. AWS WAF 구성

AWS 관리형 규칙 그룹 중 무료로 제공되는 Core rule set과 POSIX operating system을 적용했습니다. 규칙 우선순위를 설정하고 CloudWatch metrics를 활성화한 뒤, 웹 서버 앞단의 ALB에 Web ACL을 연결했습니다.

### 3. 웹 공격 및 방지 테스트

bWAPP에서 SQL Injection, XSS, OS Command Injection, Path Traversal 네 가지 공격을 세 가지 조건으로 시도해 방어 효과를 비교했습니다.

| 조건 | 결과 |
|------|------|
| WAF 미적용 + 보안 레벨 Low | 네 가지 공격 모두 성공 |
| WAF 미적용 + 보안 레벨 High | 애플리케이션 코드의 입력값 검증으로 공격 차단 |
| WAF 적용 + 보안 레벨 Low | WAF가 요청을 차단하고 403 Forbidden 응답 |

- Low 모드에서는 `/etc/passwd` 열람과 데이터베이스 테이블 및 계정 정보 추출까지 가능했습니다.
- High 모드는 출력 인코딩, 명령어 인젝션 필터, 경로 검증 함수 같은 입력값 검증·필터링 로직으로 방어되는 것을 소스 코드로 확인했습니다.
- WAF 대시보드의 Top 10 rules, Attack types, 샘플링된 요청을 확인해 XSS와 Path Traversal 페이로드가 실제로 탐지·차단된 기록을 분석했습니다.

### 4. AWS 보안 진단

체크리스트를 기준으로 세 영역을 점검하고 미흡한 항목은 직접 설정을 변경했습니다.

| 영역 | 점검 항목 |
|------|-----------|
| 계정 관리 | IAM 사용자 정리 및 태그 관리, 그룹 단위 권한 부여, Key Pair 접근·보관 관리(S3), 루트 계정 대신 IAM 사용, Access Key 관리, MFA 설정, 패스워드 정책 |
| 리소스 관리 | 보안 그룹 ANY 설정 및 불필요 정책, 네트워크 ACL, 라우팅 테이블, 인터넷·NAT 게이트웨이, S3 퍼블릭 액세스 차단, RDS 서브넷 가용 영역, ELB 설정 |
| 운영 관리 | EBS·RDS·S3·CloudWatch 암호화, CloudTrail 추적, 인스턴스·RDS·S3 로깅, VPC 플로우 로그 |

### 5. Veritas 보안 솔루션 적용

Windows Server 2022에 Active Directory를 설치해 도메인 환경을 만들고, Enterprise Vault와 Merge1을 차례로 구축했습니다. 이후 아래 시나리오로 정보 유출 탐지를 확인했습니다.

1. 직원이 개인 메일에 회사 내부 문서를 첨부하고, 숨은 참조로 외부 주소에도 함께 전송합니다.
2. 수신자 화면에서는 숨은 참조 주소가 보이지 않습니다.
3. Enterprise Vault 저널 아카이브에서 송수신된 모든 메일이 보관된 것을 확인합니다.
4. 아카이브 관리자가 리뷰 화면에서 메일 본문과 첨부 파일을 열어, 외부로 나간 주소와 유출된 문서를 확인합니다.

## 주요 결과

- WAF를 적용한 환경에서는 Low 모드에서 모두 성공했던 공격이 차단되었습니다.
- 보안 진단으로 불필요한 계정, 패스워드 정책, 암호화, 로깅 설정을 점검하고 개선했습니다.
- Veritas 아카이브로 숨은 참조를 통한 외부 전송까지 추적할 수 있음을 확인했습니다.

## 내가 맡은 역할

**팀장**

- 본사 환경 구축: AWS WAF
- 보안 진단: 계정 관리
- 공격 및 방지: SQL Injection
- Veritas: 사내 이메일 보안

팀장으로서 담당 업무에 더해 프로젝트 전체 내용을 파악했고, 팀원들이 맡은 부분에서 부족한 점을 찾아 보완했습니다. 오류가 생기는 지점에서는 팀원들과 함께 원인을 찾아 해결하며 협업했습니다.

## 배운 점

- AWS 클라우드의 보안 설정과 취약점 점검, 웹 공격 방어와 로그 분석까지 이어지는 보안 실무 흐름을 경험했습니다.
- Veritas 솔루션을 직접 구축하고 정보 유출을 탐지해 보면서, 보안 솔루션의 활용과 운영 방식을 이해했습니다.
- 공격을 직접 수행해 보고 로그에서 차단 기록을 확인하면서, 실제 위협을 분석하고 대응하는 관점을 익혔습니다.

## 안내

- bWAPP은 학습용으로 만들어진 취약한 웹 애플리케이션이며, 모든 공격 테스트는 팀이 직접 구축한 실습 환경에서만 수행했습니다.
- 이 저장소의 은행은 가상의 사례이며, 실제 기관의 환경이나 보안 진단 결과와는 관련이 없습니다.
