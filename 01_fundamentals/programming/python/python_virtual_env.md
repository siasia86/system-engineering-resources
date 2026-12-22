# Python 가상환경과 의존성 관리

venv, pip, 프로젝트 환경 관리 가이드입니다.

## 목차

| 섹션                                                                          |
|-------------------------------------------------------------------------------|
| [venv](#1-venv) / [pip](#2-pip) / [requirements.txt](#3-requirementstxt)      |
| [pyenv](#4-pyenv) / [프로젝트 구조](#5-프로젝트-구조) / [실전 팁](#6-실전-팁) |
| [요약](#7-요약)                                                               |


---

## 1. venv

### 생성/활성화/비활성화

```bash
# 가상환경 생성
python3 -m venv .venv

# 활성화
source .venv/bin/activate    # Linux/Mac
# .venv\Scripts\activate     # Windows

# 비활성화
deactivate

# 확인
which python    # /path/to/.venv/bin/python
python --version
```

- Debian·Ubuntu는 `venv`(ensurepip)가 별도 패키지라 `python3 -m venv`가 `ensurepip is not available` 오류로 실패할 수 있습니다. 이때는 `python3-venv`(또는 `python3.X-venv`) 패키지를 설치합니다.
- 가상환경 밖의 시스템 Python에서 `pip install`은 PEP 668 배포판(Ubuntu 23.04+·Debian 12+ 등)에서 `externally-managed-environment` 오류로 거부됩니다. 2절의 `pip` 명령은 가상환경을 활성화한 상태를 전제로 합니다.

### 가상환경 삭제

```bash
# 디렉토리 삭제만 하면 됨
rm -rf .venv
```

### 왜 가상환경을 쓰는가?

```
프로젝트 A: requests==2.28, flask==2.3
프로젝트 B: requests==2.31, django==4.2

→ 시스템 전역에 설치하면 버전 충돌
→ 가상환경으로 프로젝트별 격리
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. pip

### 기본 명령

```bash
# 설치
pip install requests
pip install requests==2.31.0        # 특정 버전
pip install 'requests>=2.28,<3.0'   # 버전 범위
pip install package1 package2       # 여러 패키지

# 업그레이드
pip install --upgrade requests
pip install --upgrade pip           # pip 자체 업그레이드

# 삭제
pip uninstall requests

# 목록
pip list                    # 설치된 패키지
pip list --outdated         # 업데이트 가능한 패키지
pip show requests           # 패키지 정보
```

### freeze

```bash
# 현재 설치된 패키지 목록 출력
pip freeze
# requests==2.31.0
# urllib3==2.1.0

# requirements.txt 생성
pip freeze > requirements.txt
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. requirements.txt

### 형식

```txt
# 정확한 버전 (권장). 이 문서의 번호는 형식 예시이며 알려진 취약점이 있는 옛 판도 있으므로 최신 판을 확인해 씀
requests==2.31.0
flask==3.0.0

# 버전 범위
pyyaml>=6.0,<7.0
boto3~=1.34.0    # 1.34.x 허용

# 최소 버전
paramiko>=3.0

# Git 저장소
# git+https://github.com/user/repo.git@main

# 개발 의존성은 별도 파일
# -r requirements-dev.txt
```

### 설치

```bash
# requirements.txt에서 설치
pip install -r requirements.txt

# 개발 환경
pip install -r requirements-dev.txt
```

### requirements-dev.txt 예시

```txt
-r requirements.txt
pytest==8.0.0
black==24.1.0
flake8==7.0.0
mypy==1.8.0
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. pyenv

### 설치 및 사용

```bash
# 설치 (Linux)
curl https://pyenv.run | bash

# .bashrc에 추가
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - bash)"   # 셸 이름을 지정하면 시작 시간이 줄어듦 (zsh는 pyenv init - zsh)

# Python 버전 설치 (설치 가능한 정확한 버전은 pyenv install --list로 확인)
# 소스를 컴파일하므로 빌드 의존성 패키지를 먼저 설치: https://github.com/pyenv/pyenv/wiki#suggested-build-environment
pyenv install 3.15.2
pyenv install 3.14.10

# 버전 전환
pyenv global 3.15.2       # 사용자 기본값 (~/.pyenv/version)
pyenv local 3.14.10       # 현재 디렉토리 (.python-version 생성)
pyenv shell 3.15.2        # 현재 셸만

# 확인
pyenv versions
pyenv version
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 프로젝트 구조

### 기본 구조

```
my-project/
├── .venv/                  # 가상환경 (git 제외)
├── .python-version         # pyenv 버전 지정
├── .gitignore
├── requirements.txt        # 운영 의존성
├── requirements-dev.txt    # 개발 의존성
├── src/
│   └── myapp/
│       ├── __init__.py
│       └── main.py
├── tests/
│   └── test_main.py
└── README.md
```

### .gitignore

```gitignore
# 가상환경
.venv/
venv/
env/

# Python
__pycache__/
*.pyc
*.pyo
*.egg-info/
dist/
build/

# IDE
.idea/
.vscode/
*.swp
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 실전 팁

### 새 프로젝트 시작

```bash
mkdir my-project && cd my-project
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install requests pyyaml  # 필요한 패키지
pip freeze > requirements.txt
```

### 기존 프로젝트 참여

```bash
git clone <repo-url>
cd <project>
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### pipx (CLI 도구 격리 설치)

```bash
# 설치 (Ubuntu 23.04+·Debian 12+·Fedora 38+는 PEP 668로 pip 설치가 막히므로 배포판 패키지 사용)
sudo apt install pipx                  # Fedora: sudo dnf install pipx
# python3 -m pip install --user pipx   # 그 밖의 배포판
pipx ensurepath

# CLI 도구를 격리된 환경에 설치
pipx install black
pipx install ansible
pipx install httpie

# 시스템 어디서든 사용 가능
black --check .
ansible --version
```

### uv (차세대 패키지 관리자)

uv의 대체 도구 표, 시스템 Python을 바꾸지 않는 설치, 프로젝트 관리는 [uv 문서](./python_uv.md)에서 자세히 다룹니다.

```bash
# 설치 (공식 독립 설치기. PEP 668 배포판은 venv 밖 pip install이 막힘)
# 서버·공용 계정에서는 uv 문서 4절의 sha256 대조 설치를 권장
curl -LsSf https://astral.sh/uv/install.sh | sh
# `uv`를 찾지 못하면 새 셸을 열거나: source "$HOME/.local/bin/env"
# pipx install uv                     # 또는 PyPI에서 격리 설치

# 가상환경 생성
uv venv .venv
source .venv/bin/activate

# 패키지 설치 (pip보다 10~100배 빠름: uv 공식 설명)
uv pip install requests pyyaml
uv pip install -r requirements.txt

# requirements.txt 생성
uv pip freeze > requirements.txt
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 요약

| 도구               | 용도                     |
|--------------------|--------------------------|
| `venv`             | 프로젝트별 가상환경 생성 |
| `pip`              | 패키지 설치/관리         |
| `pip freeze`       | 의존성 목록 추출         |
| `requirements.txt` | 의존성 명세              |
| `pyenv`            | Python 버전 관리         |
| `pipx`             | CLI 도구 격리 설치       |

**관련 문서:**
- [패키지](./python_packages.md) - 패키지 구조
- [subprocess](./python_subprocess.md) - 외부 명령 실행

---

## 참고 자료

- Python Documentation: [venv](https://docs.python.org/3/library/venv.html) — ★★★☆☆
- pip Documentation: [pip.pypa.io](https://pip.pypa.io/en/stable/) — ★★★☆☆
- pipx Documentation: [Install pipx](https://pipx.pypa.io/stable/how-to/install-pipx.html) — ★★★☆☆
- uv Documentation: [Installing uv](https://docs.astral.sh/uv/getting-started/installation/) — ★★★☆☆
- Python Releases: [python.org/downloads](https://www.python.org/downloads/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-20

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
