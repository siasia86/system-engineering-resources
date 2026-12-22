# 라이선스 가이드

🟡 이 문서는 학습 목적의 요약 가이드이며 법적 조언이 아닙니다. 실제 라이선스 적용 시 원문과 법률 전문가 검토를 권장합니다.

## 목차

| 섹션                                                                                                                                                   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 소프트웨어 라이선스](#1-소프트웨어-라이선스) / [2. Creative Commons 라이선스](#2-creative-commons-라이선스) / [3. 라이선스 비교](#3-라이선스-비교) |
| [4. 선택 가이드](#4-선택-가이드) / [5. 실무 적용](#5-실무-적용) / [6. 주의사항 & FAQ](#6-주의사항--faq)                                                |
| [7. 실전 팁](#7-실전-팁) / [8. 라이선스 목록](#8-라이선스-목록)                                                                                        |

---

## 1. 소프트웨어 라이선스

### MIT License

> 1980년대 후반 MIT에서 X Window System 등의 배포에 쓰기 시작한 것으로 알려짐(정확한 기원은 미확인, 아래 OSI 원문 페이지에는 연혁 설명이 없음). 현재 가장 널리 사용되는 오픈소스 라이선스 중 하나.
> — [OSI](https://opensource.org/licenses/MIT)

가장 자유로운 라이선스. 출처 표시만 하면 상업적 사용, 수정, 배포 모두 허용.
원문: [opensource.org/licenses/MIT](https://opensource.org/licenses/MIT)

```
MIT License

Copyright (c) 2026 siasia86

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

> 상업적 사용 ✅ / 수정 ✅ / 배포 ✅ / 특허 🟡 명시 없음 / 출처 표시 의무 ✅ → [비교표](#3-라이선스-비교)

---

### Apache License 2.0

> 2004년 Apache Software Foundation이 v2.0 발표. v1.0의 광고 조항은 v1.1(2000)에서 제거되었고, v2.0에서 특허 조항을 명시.
> — [Apache Software Foundation](https://www.apache.org/licenses/LICENSE-2.0)

MIT와 유사하나 특허 사용 권한 명시. 기업 환경에서 선호.
원문: [apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0)

```
Apache License 2.0

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.

3. Grant of Patent License. ... each Contributor hereby grants to
You a perpetual, worldwide, non-exclusive, no-charge, royalty-free,
irrevocable (except as stated in this section) patent license to
make, have made, use, offer to sell, sell, import, and otherwise
transfer the Work, ...
```

> 상업적 사용 ✅ / 수정 ✅ / 배포 ✅ / 특허 ✅ / 출처 표시 의무 ✅ → [비교표](#3-라이선스-비교)

---

### GNU GPL v3

> 1989년 Richard Stallman이 GNU 프로젝트를 위해 작성. v2(1991) → v3(2007)로 특허 및 DRM 조항 강화.
> — [Free Software Foundation](https://www.gnu.org/licenses/gpl-3.0.html)

수정 배포 시 동일 라이선스(GPL) 적용 의무. Copyleft.
원문: [gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0.html)

아래 블록은 원문이 아니라 주요 의무를 영어로 줄인 요약입니다.

```
GNU General Public License v3.0 (summary, not the license text)

You may copy, distribute and modify the software as long as you
track changes/dates in source files. Any modifications must also
be made available under the GPL along with build & install instructions.
```

> 상업적 사용 ✅ / 수정 ✅ / 배포 ✅ / 특허 ✅ / 동일 라이선스 의무 ✅ (강제) → [비교표](#3-라이선스-비교)

#### GPL v2 강제 공개 사례 — Microsoft Hyper-V (2009)

Linux 커널은 GPL v2를 사용합니다. GPL v2 코드를 포함한 소프트웨어를 소스코드 제공 없이 바이너리로만 배포하면 소스코드 공개 의무 위반 문제가 생길 수 있습니다.

2009년 Microsoft의 Hyper-V Linux Integration Services(LIS) 드라이버가 GPL v2 Linux 커널 코드를 포함한 채 바이너리로만 배포됐다는 GPL 위반 의혹이 제기됐습니다.

Microsoft는 2009년 7월 Hyper-V 드라이버 코드를 GPL v2로 Linux 커널 staging 트리에 기여했습니다. Microsoft 개발자가 작성한 첫 6개 commit(헤더, 가상 버스, 블록·네트워크·저장소 드라이버)의 추가 줄 수는 합계 19,680줄로 약 20,000줄이며, Linux 2.6.32에 포함됐습니다. Microsoft가 Linux 커널에 코드를 기여한 첫 사례로 널리 소개되지만, 이 문서에서는 "첫 사례"를 1차 자료로 확인하지 못했습니다.

```
GPL v2 쟁점 흐름:
Hyper-V LIS (GPL v2 코드 포함)
    → 바이너리만 배포 (소스 미공개)
    → GPL v2 위반 의혹
    → 약 20,000줄 소스코드 Linux 커널에 공개 기여
```

🟡 이 사례는 GPL v2 기반이며, 현재 섹션의 GPL v3와 조항 구성이 다를 수 있습니다.

> — [Linux Kernel Mailing List, 2009](https://lkml.org/lkml/2009/7/20/264)
>
> 줄 수 근거: torvalds/linux의 첫 commit [565e7dc81d9f](https://github.com/torvalds/linux/commit/565e7dc81d9f) "Staging: hv: add the Hyper-V api header files"(작성자 Hank Janssen, 2009-07-13)부터 [bef4a34a281e](https://github.com/torvalds/linux/commit/bef4a34a281e) "Staging: hv: add the Hyper-V virtual storage driver"까지 6개 commit의 추가 줄 수(3,953 + 1,052 + 7,108 + 1,654 + 3,533 + 2,380). 2026-12-21 GitHub API로 확인.

#### Tivoization 방지 조항 (GPL v2 → v3 핵심 변경)

위 Hyper-V 사례처럼 GPL v2는 소스코드 공개만 요구했습니다. TiVo는 이 허점을 이용했습니다.

TiVo는 GPL v2 Linux 커널을 사용하면서 하드웨어 서명으로 수정된 소프트웨어의 실행을 차단했습니다.
소스코드는 공개했지만 실제로 수정해서 실행할 수 없는 구조 — GPL의 취지를 우회한 사례입니다.

```
GPL v2 허점 (Tivoization):
소스코드 공개 ✅  →  GPL v2 준수
하드웨어 서명으로 수정 실행 차단 ✅  →  GPL v2상 허용

GPL v3 대응:
소스코드 공개 ✅  +  설치 정보(서명 키 등) 제공 ✅  →  GPL v3 준수
```

GPL v3는 이를 막기 위해 **설치 정보(Installation Information) 제공 의무**를 추가했습니다(제6조).
목적 코드를 사용자 제품(User Product, 가정용 기기 등)에 담아 배포할 때는 소스코드뿐 아니라 수정된 소프트웨어를 실제로 설치·실행할 수 있는 정보(서명 키 등)도 함께 제공해야 합니다. 배포자와 제3자 누구도 수정된 목적 코드를 그 제품에 설치할 수 없는 경우(예: ROM에 고정)라면 이 의무가 적용되지 않습니다.

> — [FSF: Why Upgrade to GPL v3](https://www.gnu.org/licenses/rms-why-gplv3.html)

---

### BSD License

> 1980년대 UC Berkeley의 BSD Unix 배포를 위해 작성. 원래 4-Clause였으나 광고 조항 논란으로 1999년 이 조항을 삭제해 3-Clause가 되었고, 2-Clause는 여기서 조항 하나를 더 뺀 형태.
> — [OSI](https://opensource.org/licenses/BSD-2-Clause)

MIT와 유사. 2-Clause(Simplified)와 3-Clause(New) 두 종류.
원문: [opensource.org/licenses/BSD-2-Clause](https://opensource.org/licenses/BSD-2-Clause)

```
BSD 2-Clause License

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:
1. Redistributions of source code must retain the above copyright notice.
2. Redistributions in binary form must reproduce the above copyright notice.
```

- **2-Clause**: 출처 표시 + 보증 부인
- **3-Clause**: 2-Clause + 허락 없이 저작권자·기여자 이름을 파생 제품 홍보·보증에 쓰는 것 금지

#### 광고 조항 이슈 (4-Clause → 3-Clause)

원래 BSD는 4-Clause로 "광고 자료에 UC Berkeley 출처 표시 의무" 조항이 포함되어 있었습니다.
이 조항이 GPL과 호환되지 않아 FSF로부터 비호환 판정을 받았으며, 수백 개 기여자 각각의 출처를 광고에 표시해야 하는 현실적 문제가 발생했습니다.

1999년 UC Berkeley가 공식적으로 광고 조항(3번째 조항)을 삭제하여 현재의 3-Clause(New BSD)가 됐습니다.
이후 이름 사용(홍보·보증) 금지 조항까지 뺀 2-Clause(Simplified BSD)도 널리 사용됩니다.

> BSD 4-Clause는 GPL 비호환으로 FSF가 사용 비권장. 3-Clause·2-Clause는 GPL 호환이지만, FSF는 허용적 라이선스로 Apache 2.0을 더 낫다고 봄.
> — [FSF License List](https://www.gnu.org/licenses/license-list.html#OriginalBSD)

[⬆ 목차로 돌아가기](#목차)

---

## 2. Creative Commons 라이선스

문서, 이미지, 콘텐츠에 사용. 코드에는 부적합.

| 라이선스        | 상업적 사용 | 수정 | 동일 라이선스 | 설명                        |
|-----------------|:-----------:|:----:|:-------------:|-----------------------------|
| **CC BY**       | ✅          | ✅   | ❌            | 출처 표시만                 |
| **CC BY-SA**    | ✅          | ✅   | ✅            | 출처 + 동일 라이선스        |
| **CC BY-NC**    | ❌          | ✅   | ❌            | 출처 + 비상업               |
| **CC BY-ND**    | ✅          | ❌   | ❌            | 출처 + 수정 금지            |
| **CC BY-NC-SA** | ❌          | ✅   | ✅            | 출처 + 비상업 + 동일        |
| **CC BY-NC-ND** | ❌          | ❌   | ❌            | 출처 + 비상업 + 수정 금지   |
| **CC0**         | ✅          | ✅   | ❌            | 퍼블릭 도메인 (출처 불필요) |

이 저장소의 문서는 **CC BY 4.0**, 문서 안 코드 예제는 **MIT** 적용([LICENSE.md](LICENSE.md)) — 출처 표시 시 자유롭게 사용 가능.
원문: [creativecommons.org/licenses/by/4.0](https://creativecommons.org/licenses/by/4.0/)

[⬆ 목차로 돌아가기](#목차)

---

## 3. 라이선스 비교

### 소프트웨어 라이선스

| 라이선스     | 상업적 사용 | 수정 | 특허 | 동일 라이선스 | 난이도 |
|--------------|:-----------:|:----:|:----:|:-------------:|--------|
| MIT          | ✅          | ✅   | 🟡   | ❌            | 쉬움   |
| Apache 2.0   | ✅          | ✅   | ✅   | ❌            | 보통   |
| GPL v3       | ✅          | ✅   | ✅   | ✅            | 복잡   |
| BSD 2-Clause | ✅          | ✅   | 🟡   | ❌            | 쉬움   |
| LGPL         | ✅          | ✅   | ✅   | 라이브러리만  | 복잡   |

🟡 특허 열의 🟡 표기는 특허 사용 권한이 명시되지 않았다는 뜻입니다.

### 라이선스 호환성

```
MIT ──────────────────────────────> GPL v3 (포함 가능)
Apache 2.0 ──────────────────────> GPL v3 (포함 가능)
GPL v2 only ─────────────────────> GPL v3 (불가, "v2 or later"는 가능)
GPL v3 ──────────────────────────> MIT (불가, GPL이 더 제한적)
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 선택 가이드

### 빠른 결정 플로우차트

```
코드인가?
├── YES
│   ├── 최대한 자유롭게 → MIT
│   ├── 특허 보호 필요 → Apache 2.0
│   ├── 파생물도 오픈소스 강제 → GPL v3
│   └── 라이브러리, 파생물 일부만 → LGPL
└── NO (문서/콘텐츠)
    ├── 출처 표시만 → CC BY 4.0
    ├── 비상업 제한 → CC BY-NC 4.0
    └── 제한 없음 → CC0
```

### 상황별 추천

| 상황                   | 추천 라이선스       | 이유                     |
|------------------------|---------------------|--------------------------|
| 개인 오픈소스 프로젝트 | MIT                 | 단순, 광범위한 사용 허용 |
| 기업 오픈소스 프로젝트 | Apache 2.0          | 특허 보호 명시           |
| 커뮤니티 중심 프로젝트 | GPL v3              | 파생물 오픈소스 강제     |
| 기술 문서/학습 자료    | CC BY 4.0           | 출처 표시 후 자유 사용   |
| 개인 블로그            | CC BY-NC 4.0        | 비상업 제한              |
| 예제 코드              | MIT 또는 CC0        | 제약 없이 사용 가능      |
| 회사 내부 문서         | All Rights Reserved | 외부 공개 금지           |

### 체크리스트

```
□ 코드인가, 문서/콘텐츠인가?
□ 상업적 사용을 허용할 것인가?
□ 파생물에도 동일 라이선스를 강제할 것인가?
□ 특허 보호가 필요한가?
□ 기여자들의 동의(CLA)가 필요한가?
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 실무 적용

### README.md 하단 표시

```markdown
## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

© 2026 siasia86
```

### 기술 문서 하단 표시

```markdown
---

**작성일**: 2026-04-30

**마지막 업데이트**: 2026-12-14

© 2026 siasia86. Licensed under CC BY 4.0.
```

### LICENSE 파일 생성

```bash
# GitHub에서 저장소 생성 시 자동 추가 가능
# 또는 수동 생성

# MIT LICENSE 파일 예시 (연도와 siasia86은 자신의 것으로 바꿈. 기존 LICENSE 파일은 덮어씀)
cat > LICENSE << 'LICEOF'
MIT License

Copyright (c) 2026 siasia86

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
LICEOF
```

### GitHub 라이선스 설정

```bash
# 1. 저장소 생성 시: Add a license 선택
# 2. 기존 저장소: 루트에 LICENSE 파일 추가
# 3. GitHub이 자동 인식하는 파일명 예시 (인식은 licensee 라이브러리가 담당)
#    LICENSE, LICENSE.md, LICENSE.txt, LICENCE, COPYING, COPYING.md, LICENSE-MIT 등
#    대소문자를 구분하지 않으며, 이름별 우선순위는 licensee의
#    lib/licensee/project_files/license_file.rb (FILENAME_REGEXES)에 정의됨
```

라이선스 배지 추가(README.md):

```markdown
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
```

### 소스 파일 헤더

```python
# Copyright (c) 2026 siasia86
# Licensed under the MIT License.
# See LICENSE file in the project root for details.
```

```bash
#!/bin/bash
# Copyright (c) 2026 siasia86. Licensed under MIT.
```

### Dual Licensing

오픈소스와 상업용 라이선스를 동시에 제공하는 방식.

```
이 소프트웨어는 두 가지 라이선스로 제공됩니다:

1. 오픈소스: GPL v3 (무료, 파생물 오픈소스 의무)
2. 상업용: 별도 계약 (유료, 파생물 비공개 가능)

상업용 라이선스 문의: contact@example.com
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 주의사항 & FAQ

### 주의사항

**라이선스 변경**
- 이미 배포된 버전의 라이선스는 일반적으로 소급 변경이 어려움
- 일반적으로 모든 기여자의 동의 필요
- 더 제한적인 라이선스로 변경 시 기존 사용자에게 영향

**라이선스 호환성**
- GPL 코드를 MIT 프로젝트에 포함 시 전체에 GPL이 적용될 수 있음
- Apache 2.0 + GPL v2 = 비호환 (GPL v3는 호환)
- CC 라이선스는 소프트웨어 코드에 부적합

**라이선스 없음 = All Rights Reserved**
- 라이선스 명시 없으면 저작권법상 모든 권리 보유
- 원칙적으로 타인이 허락 없이 사용/수정/배포할 수 없음

### FAQ

**Q. MIT와 Apache 2.0 중 뭘 선택해야 하나?**
특허 분쟁 가능성이 있는 기업 환경이면 Apache 2.0, 단순 개인 프로젝트면 MIT.

**Q. GPL 코드를 내 프로젝트에 사용하면?**
내 프로젝트 전체가 GPL 적용 대상이 될 수 있음. 상업 프로젝트라면 LGPL 또는 다른 라이선스 검토.

**Q. 라이선스를 나중에 변경할 수 있나?**
가능하지만 일반적으로 모든 기여자 동의 필요. 초기에 신중하게 선택할 것.

**Q. 출처 표시는 어떻게 하나?**
```
원본 작성자: siasia86
출처: https://github.com/siasia86/system-engineering-resources
라이선스: CC BY 4.0
```

**Q. 라이선스 위반 시 대응 방법**
1. 위반 사실 문서화 (스크린샷, URL)
2. 위반자에게 정정 요청 (이메일)
3. 플랫폼 신고 (GitHub DMCA 등)
4. 법적 조치 (필요 시)

[⬆ 목차로 돌아가기](#목차)

---

## 7. 실전 팁

### Tip 1: 프로젝트 시작 시 라이선스 결정

나중에 변경하면 기여자 동의가 필요해 복잡해집니다.

### Tip 2: LICENSE 파일은 프로젝트 루트에

```
my-project/
├── LICENSE          ← 여기
├── README.md
└── src/
```

### Tip 3: 의존성 라이선스 확인

```bash
# Python
pip-licenses --format=markdown

# Node.js
npx license-checker --summary

# Java (Maven)
mvn license:add-third-party
```

### Tip 4: SPDX 식별자 사용

```python
# SPDX-License-Identifier: MIT
# SPDX-License-Identifier: Apache-2.0
# SPDX-License-Identifier: GPL-3.0-or-later
# SPDX-License-Identifier: CC-BY-4.0
```

### Tip 5: GitHub Actions로 라이선스 자동 체크

```yaml
# .github/workflows/license-check.yml
name: License Check
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: npm ci
      # "private": true 패키지는 UNLICENSED로 판정되므로 검사에서 제외
      - run: npx license-checker --excludePrivatePackages --onlyAllow 'MIT;ISC;Apache-2.0;BSD-2-Clause;BSD-3-Clause'
```

### Tip 6: 저작권 연도

```
# 단일 연도: 최초 작성 연도 고정
© 2026 siasia86

# 범위: 최초~최근 수정 연도
© 2024-2026 siasia86
```

### Tip 7: 기여자 라이선스 동의 (CLA)

대규모 오픈소스 프로젝트에서 라이선스 변경 유연성 확보를 위해 사용.
GitHub CLA Assistant 등 도구로 자동화 가능.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 라이선스 목록

주요 오픈소스 및 콘텐츠 라이선스 이름 목록. 상세 내용은 [SPDX License List](https://spdx.org/licenses/) 참고.

### 소프트웨어 — Permissive (허용적)

`MIT` `Apache-2.0` `BSD-2-Clause` `BSD-3-Clause` `ISC` `Zlib` `Unlicense` `0BSD`
`BSD-4-Clause` `MIT-0` `BlueOak-1.0.0` `PostgreSQL` `Python-2.0`

### 소프트웨어 — Copyleft (상호 라이선스)

`GPL-2.0-only` `GPL-2.0-or-later` `GPL-3.0-only` `GPL-3.0-or-later`
`LGPL-2.0-only` `LGPL-2.1-only` `LGPL-3.0-only` `AGPL-3.0-only` `MPL-2.0` `EUPL-1.2`

### 소프트웨어 — 기타

`CDDL-1.0` `EPL-1.0` `EPL-2.0` `CPAL-1.0` `OSL-3.0`
`Artistic-2.0` `Artistic-1.0-Perl` `Ruby` `PHP-3.0`

### 폰트

`OFL-1.1` (SIL Open Font License) `GPL-2.0-only WITH Font-exception-2.0`

### 콘텐츠 — Creative Commons

`CC-BY-4.0` `CC-BY-SA-4.0` `CC-BY-NC-4.0` `CC-BY-ND-4.0`
`CC-BY-NC-SA-4.0` `CC-BY-NC-ND-4.0` `CC0-1.0`

### 데이터 / 데이터베이스

`ODbL-1.0` (Open Database License) `PDDL-1.0` `DbCL-1.0` (SPDX 미등재)

### 하드웨어 / 문서

`CERN-OHL-S-2.0` `CERN-OHL-W-2.0` `CERN-OHL-P-2.0`
`GFDL-1.3-only` (GNU Free Documentation License)

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

### 라이선스 선택 도구

- Choose a License: [choosealicense.com](https://choosealicense.com/) — ★★★☆☆
- TLDR Legal: [tldrlegal.com](https://tldrlegal.com/) — ★★☆☆☆
- SPDX License List: [spdx.org/licenses](https://spdx.org/licenses/) — ★★★☆☆

### 라이선스 원문 & 공식 문서

- GNU Licenses: [gnu.org/licenses](https://www.gnu.org/licenses/) — ★★★☆☆
- FSF 라이선스 호환성: [gnu.org/licenses/license-compatibility](https://www.gnu.org/licenses/license-compatibility.html) — ★★★☆☆
- Apache License 2.0 원문: [apache.org/licenses](https://www.apache.org/licenses/LICENSE-2.0) — ★★★☆☆
- OSI Approved Licenses: [opensource.org/licenses](https://opensource.org/licenses/) — ★★★☆☆
- Creative Commons: [creativecommons.org](https://creativecommons.org/licenses/) — ★★★☆☆
- Apache License 1.1 원문 (광고 조항 제거 설명): [apache.org/licenses/LICENSE-1.1](https://www.apache.org/licenses/LICENSE-1.1) — ★★★☆☆
- GNU GPL FAQ (GPLv2·GPLv3 호환성): [gnu.org/licenses/gpl-faq](https://www.gnu.org/licenses/gpl-faq.html#v2v3Compatibility) — ★★★☆☆
- GNU BSD License Problem: [gnu.org/licenses/bsd](https://www.gnu.org/licenses/bsd.html) — ★★★☆☆

### GitHub & 실무

- GitHub Licensing a Repository: [docs.github.com](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) — ★★★☆☆
- pip-licenses (`--format` 값): [github.com/raimon49/pip-licenses](https://github.com/raimon49/pip-licenses) — ★★★☆☆
- License Maven Plugin goals: [mojohaus.org/license-maven-plugin](https://www.mojohaus.org/license-maven-plugin/plugin-info.html) — ★★★☆☆
- license-checker (`node_modules` 기준 검사): [github.com/davglass/license-checker](https://github.com/davglass/license-checker) — ★★★☆☆

### 법적 근거

- 한국 저작권법: [law.go.kr](https://www.law.go.kr/법령/저작권법) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-03-25

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.

