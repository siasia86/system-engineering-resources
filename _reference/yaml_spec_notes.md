---
name: yaml-spec-notes
description: YAML 1.2/1.1 스펙 참조 노트. Ansible, Kubernetes YAML 작성 시 참조.
tags:
  - yaml
  - spec
  - ansible
  - kubernetes
last_checked: 2026-11-09
sources:
  - https://yaml.org/spec/1.2.2/
  - https://yaml.org/spec/1.1/
  - https://yaml.org/type/int.html
  - https://docs.ansible.com/projects/ansible/latest/reference_appendices/YAMLSyntax.html
  - https://yaml-multiline.info/
---

# YAML Spec 공식 노트

## 1. 블록 스칼라 (§ 8.1)

### 출처: YAML 1.2.2 Spec § 8.1 Block Scalar Styles

- Literal (`|`): 줄바꿈 보존 (§ 8.1.2)
- Folded (`>`): 줄바꿈을 공백으로 변환 (§ 8.1.3)
- Chomping indicator: 끝 개행 처리 (§ 8.1.1.2)
  - strip (`-`): 끝 개행 제거
  - clip (기본): 개행 1개 유지
  - keep (`+`): 모든 끝 개행 유지

### 확인 사항

- `>` 모드에서 빈 줄은 줄바꿈으로 유지됨 — Spec § 6.5 Line Folding "empty lines are interpreted as a line feed" (더 들여쓴 줄도 접히지 않음)
- 들여쓰기 지시자(숫자): `|2`, `>4` 등으로 들여쓰기 칸 수 명시 가능

## 2. 앵커와 별칭 (§ 7.1)

### 출처: YAML 1.2.2 Spec § 7.1 Alias Nodes

- `&anchor`: 앵커 정의
- `*anchor`: 별칭 참조 (동일 노드 재사용)
- Merge Key (`<<`): YAML Spec에는 없음 — PyYAML/libyaml 확장 기능
  - 출처: https://yaml.org/type/merge.html (YAML 1.1 type)
  - Ansible/Docker Compose에서 지원

## 3. Boolean 해석 차이 (Norway 문제)

### YAML 1.1 (PyYAML, Ansible 사용)

Boolean으로 해석되는 값:
- `y`, `Y`, `yes`, `Yes`, `YES`
- `n`, `N`, `no`, `No`, `NO`
- `true`, `True`, `TRUE`
- `false`, `False`, `FALSE`
- `on`, `On`, `ON`
- `off`, `Off`, `OFF`

출처: https://yaml.org/type/bool.html (YAML 1.1 tag repository)

- PyYAML(Ansible)은 위 목록 중 `y`·`Y`·`n`·`N`은 boolean이 아닌 문자열로 읽음

### YAML 1.2

Boolean: Core Schema는 `true`·`True`·`TRUE`·`false`·`False`·`FALSE`만 해당 (`yes`·`on` 등은 문자열), JSON Schema는 `true`·`false`만

출처: YAML 1.2.2 Spec § 10.3.2 Tag Resolution (Core Schema)

### Ansible 확인

- Ansible은 PyYAML 사용 → YAML 1.1 규칙 적용
- 출처: https://docs.ansible.com/projects/ansible/latest/reference_appendices/YAMLSyntax.html
  - "Boolean conversion is helpful, but this can be a problem when you want a literal yes or other boolean values as a string." (Gotchas 절)

## 4. 숫자 해석

### YAML 1.1

- `0777`: 8진수 (`0o777`은 1.1 정수 형식이 아님)
- `0x1A`: 16진수
- `3.10`: float (→ 3.1)
- `01234`: 8진수로 해석 가능 (leading zero)

### YAML 1.2

- `0o777`: 8진수
- `0x1A`: 16진수
- `01234`: Core Schema에서 10진수 정수 1234 (leading zero가 8진수를 뜻하지 않음)

출처: YAML 1.2.2 Spec § 10.3.2 (Core Schema integer/float 정규식)

## 5. 탭 금지

출처: YAML 1.2.2 Spec § 6.1 Indentation Spaces, § 6.2 Separation Spaces
- "tab characters must not be used in indentation"
- 들여쓰기가 아닌 토큰 사이 구분 공백(§ 6.2)과 스칼라 내용에는 탭을 쓸 수 있음

## 6. Ansible YAML 특이사항

출처: https://docs.ansible.com/projects/ansible/latest/reference_appendices/YAMLSyntax.html

- `{{ variable }}` — Jinja2 템플릿, 값 시작 시 따옴표 필수
  - `value: "{{ my_var }}"` (따옴표 없으면 YAML dict로 해석)
- `raw` 모듈: Python 불필요, YAML 파싱은 Controller에서 수행
- `environment` 키: 모든 값은 문자열로 변환됨

## 7. 미확인 사항

- 없음 (모든 내용 공식 문서에서 확인 완료)
