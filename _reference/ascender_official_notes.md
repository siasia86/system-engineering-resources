---
name: ascender-official-notes
description: Ascender와 Ascender Operator의 릴리스, 설치 결함, 설치 방식, 승인 권한, Vault 조회 공식 저장소 검증 노트.
tags:
  - ascender
  - awx
  - ansible
last_checked: 2026-12-22
sources:
  - https://github.com/ctrliq/ascender
  - https://github.com/ctrliq/ascender-operator
  - https://github.com/ctrliq/ascender-operator/pull/80
  - https://github.com/ctrliq/ascender-operator/issues/79
  - https://github.com/ctrliq/ascender-operator/issues/85
  - https://github.com/ctrliq/ascender-install
  - https://docs.djangoproject.com/en/5.2/ref/settings/#csrf-trusted-origins
---

# Ascender 공식 저장소 참조 노트

## 1. 릴리스

| 저장소            | 최신 릴리스 | 게시일     | 라이선스   |
|-------------------|-------------|------------|------------|
| ascender          | 25.7.1      | 2026-12-11 | Apache-2.0 |
| ascender-operator | 25.7.1      | 2026-12-11 | Apache-2.0 |
| ascender-install  | 25.7.1      | 2026-12-11 | Apache-2.0 |

- Operator 이미지 `ghcr.io/ctrliq/ascender-operator:25.7.1`의 index digest: `sha256:cd361b62739646ca82e1fb9fb0dc02907bb5e459fd42655d4218b3d78a60c5cc` (2026-12-22 레지스트리 조회)

## 2. 알려진 문제

| 번호 | 상태                                | 내용                                                                                       |
|------|-------------------------------------|--------------------------------------------------------------------------------------------|
| #79  | 닫힘 (2026-12-14)                   | `kubernetes.core` 7.0.0에서 `return_code`가 없어져 25.7.1 새 설치가 Django 초기화에서 실패 |
| #80  | `devel` 병합 (2026-12-14), 미릴리스 | `return_code` 6곳을 `rc`로 바꾸고 collection 판 고정                                       |
| #85  | 열림 (2026-12-19)                   | 복원의 `cat tower.db \| pg_restore`가 `pipefail` 아래에서 141로 실패                       |

#85 본문: 1.9MB 덤프는 4회 모두 141, 0.9MB 덤프는 통과, `pg_restore ... < tower.db`로 바꾸면 완료(작성자 보고).

25.7.1의 복원 역할은 `AscenderRestore`의 `deployment_name`·`backup_pvc`·`backup_dir`로 동작하고 관리 Pod는 PVC를 `/backups`에 mount합니다. 백업 파일은 `awx_object`·`secrets.yml`·`tower.db`이며, Secret 이름 필드가 없으면 `<리소스 이름>-secret-key` 같은 기본 이름을 확인합니다.

25.7.1 태그 원본에서 `return_code`는 `roles/installer/tasks/drain_control_nodes.yml`(2곳), `roles/installer/tasks/initialize_django.yml`(3곳), `roles/restore/tasks/init.yml`(1곳)에 있습니다.

## 3. 설치 방식

- Operator: `github.com/ctrliq/ascender-operator/config/default?ref=<태그>`를 kustomize로 적용하고 `Ascender`(`ascender.ansible.com/v1beta1`) 리소스를 만듭니다. `AWX`(`awx.ansible.com`) 그룹도 함께 정의되어 있습니다.
- 관리 DB 기본 이미지는 PostgreSQL 18(`quay.io/sclorg/postgresql-18-c9s`)입니다.
- `postgres_data_volume_init` 기본값은 `false`, 초기화 명령 기본값은 `chown 26:0`·`chmod 700`입니다.
- 설치 프로그램(ascender-install)은 `k8s_platform`으로 k3s·EKS·AKS·GKE·RKE2·DKP·OCP·TKGI를 지원합니다. k3s는 운영용이 아닌 시험용으로 안내합니다. 25.7.1의 `ASCENDER_OPERATOR_VERSION` 기본값은 25.7.1입니다.

## 4. 승인 권한과 Vault 조회

- `WorkflowApprovalAccess.can_approve_or_deny`: workflow의 `approval_role` 또는 superuser. `approval_role`의 상위에는 workflow `admin_role`과 조직 `approval_role`이 있습니다.
- `credential_plugins/hashivault.py`의 KV 조회 입력: `url`, `token` 또는 `role_id`·`secret_id`, `cacert`, `default_auth_path`, `api_version`; 조회 항목 `secret_backend`, `secret_path`, `secret_key`, `secret_version`.

## 5. 프록시 뒤 CSRF 설정

- 25.7.1 `ascender/settings/defaults.py`: `CSRF_TRUSTED_ORIGINS = []`, `SECURE_PROXY_SSL_HEADER`는 설정하지 않음. Operator의 nginx는 `X-Forwarded-Proto https`를 보내지만 Operator 설정 템플릿에는 두 값이 없음.
- Django 문서: `Origin`이 있는 요청은 `Host`의 출처와 일치해야 하며, 다른 출처는 `CSRF_TRUSTED_ORIGINS`에 적음.
- ascender-install 25.7.1의 k3s 배포 템플릿은 `extra_settings`로 `http`·`https` 주소를 `CSRF_TRUSTED_ORIGINS`에 넣음.

## 6. 이 노트의 범위 밖

- 설치·실행은 하지 않았습니다. 설치 성공, 직접 실행 403, 승인·거부 흐름, AppRole 조회와 secret_id 교체, 재부팅 뒤 기동, 백업 완료, `return_code`와 #85 복원 명령 줄을 함께 고친 이미지로 한 같은 클러스터·같은 판의 복원 1회는 별도 시험 환경에서 받은 관찰이며 공식 근거가 아닙니다.
- 브라우저 관리자 로그인은 별도 시험 환경의 사용자 확인 관찰입니다(2026-12-23).
- 화면 메뉴 이름, 업그레이드, 다른 클러스터로의 복원은 확인하지 않았습니다.

---

**작성일**: 2026-12-22

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
