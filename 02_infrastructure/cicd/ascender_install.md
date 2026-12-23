# Ascender 설치 가이드
<!-- reference: _reference/ascender_official_notes.md -->

Ascender(AWX를 바탕으로 만든 Ansible 웹 UI·API)를 Linux 서버 한 대에 설치하고 HTTPS로 로그인 확인까지 하는 문서입니다. 개념과 사용법은 [Ascender 가이드](ascender_guide.md)를 봅니다.

> 기준 판은 Ascender·Ascender Operator 25.7.1, k3s v1.37.4+k3s1이며 확인일은 2026-12-22입니다.
>
> - 25.7.1 Operator 이미지는 새 설치에서 관리자 계정이 만들어지지 않는 결함이 있어, 이 문서는 고친 이미지를 직접 만들어 씁니다([4절](#4-operator-이미지-고치기)). 새 판이 나왔으면 [릴리스 목록](https://github.com/ctrliq/ascender-operator/releases)을 먼저 확인합니다.
> - 같은 구성(k3s 단일 노드, 고친 Operator 이미지, PostgreSQL 18, Traefik 443)은 Ubuntu 24.04 VM(4 vCPU·8GB)에서 한 번 설치에 성공한 관찰이 있습니다. 이 문서의 명령을 그대로 실행해 확인한 것은 아니므로 버려도 되는 시험 VM에서 먼저 따라 합니다.
> - 같은 시험에서 재부팅 뒤 34초 만에 API가 응답하고 작업 1건이 성공한 것(한 번), `AscenderBackup`이 약 1분에 끝나고 서버 밖 사본의 SHA-256과 DB 목록이 맞은 것을 관찰했습니다.
> - 같은 시험에서 네임스페이스를 지운 뒤 백업으로 되살리는 복원이 한 번 성공한 것을 관찰했습니다([9절 복원](#복원)). 이 시험은 [4절](#4-operator-이미지-고치기)의 두 수정을 모두 넣은 이미지로 했습니다.
> - 같은 시험 환경에서 브라우저로 관리자 로그인이 되는 것을 확인했습니다(2026-12-23).
> - 확인하지 않음: 다른 클러스터로의 복원, 다른 판으로 업그레이드

## 목차

| 단계 | 섹션                                                                                                                          |
|------|-------------------------------------------------------------------------------------------------------------------------------|
| 준비 | [1. 완성 모습](#1-완성-모습) / [2. 준비물](#2-준비물)                                                                         |
| 설치 | [3. k3s 설치](#3-k3s-설치) / [4. Operator 이미지 고치기](#4-operator-이미지-고치기) / [5. Operator 설치](#5-operator-설치)    |
| 기동 | [6. 인증서와 비밀값 만들기](#6-인증서와-비밀값-만들기) / [7. Ascender 배포](#7-ascender-배포) / [8. 검증](#8-검증)            |
| 운영 | [9. 백업](#9-백업) / [10. 문제 해결](#10-문제-해결) / [11. 제거](#11-제거) / [12. 공식 설치 프로그램](#12-공식-설치-프로그램) |

---

## 1. 완성 모습

```text
+---------------------------- Linux server ----------------------------+
|                                                                      |
|  k3s (single node)                                                   |
|      │                                                               |
|      ├── traefik ingress :443 ──▶ service ascender-service           |
|      │                                                               |
|      └── namespace: ascender                                         |
|            ├── ascender-operator-controller-manager                  |
|            ├── ascender-web   (web UI, REST API)                     |
|            ├── ascender-task  (job scheduler, execution)             |
|            └── ascender-postgres-18 (volume: local-path)             |
|                                                                      |
+----------------------------------------------------------------------+
```

Operator는 `Ascender`라는 사용자 정의 리소스를 읽어 나머지 구성 요소를 만듭니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 준비물

| 항목    | 기준                                                                                |
|---------|-------------------------------------------------------------------------------------|
| OS      | Ubuntu 24.04 x86_64 (이 문서의 패키지 명령 기준)                                    |
| 사양    | 4 vCPU·8GB 권장. 공식 설치 프로그램의 최소 사양은 2 vCPU·8GB(Ledger 포함)·빈 20GB   |
| 권한    | `sudo` 가능한 계정                                                                  |
| 이름    | 접속에 쓸 DNS 이름 하나. 이 문서는 `ascender.example.com`                           |
| 인터넷  | `get.k3s.io`, `github.com`, `ghcr.io`, `quay.io`에 나갈 수 있어야 함                |
| 열 포트 | 바깥에는 443/tcp만 ([k3s 단일 노드 점검](../containers/k3s.md#서비스-서버로-둘-때)) |

```bash
sudo apt-get update
sudo apt-get install -y curl git openssl podman
mkdir -p ~/ascender && cd ~/ascender
```

이후 명령은 모두 `~/ascender`에서 실행합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. k3s 설치

판을 고정하고 Secret 저장 암호화를 켜서 설치합니다.

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.37.4+k3s1 sh -s - --secrets-encryption
```

```bash
sudo k3s kubectl get nodes                # STATUS Ready
sudo k3s secrets-encrypt status           # Encryption Status: Enabled
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. Operator 이미지 고치기

25.7.1 Operator 이미지에는 `kubernetes.core` 7.0.0이 들어 있는데, 이 판에서 없어진 `return_code` 값을 Operator가 3개 파일 6곳에서 읽습니다. 새 설치에서는 Pod가 모두 정상으로 보여도 `admin` 계정이 만들어지지 않습니다. 공식 저장소는 이 수정([ascender-operator#80](https://github.com/ctrliq/ascender-operator/pull/80))을 `devel` branch에 병합했지만 확인일 현재 담긴 릴리스가 없습니다.

복원에도 결함이 하나 있습니다. `roles/restore/tasks/postgres.yml`이 `pipefail` 아래에서 `cat tower.db | pg_restore`를 실행해, 데이터가 다 들어간 뒤에도 141로 실패하고 복원이 반복될 수 있습니다([ascender-operator#85](https://github.com/ctrliq/ascender-operator/issues/85), 확인일 현재 열림). issue의 제안대로 파일을 `pg_restore`의 표준 입력으로 바로 넘기게 바꿉니다.

공식 이미지를 digest로 고정하고 이 두 가지만 고친 이미지를 만듭니다.

```bash
cat > Containerfile <<'EOF'
FROM ghcr.io/ctrliq/ascender-operator@sha256:cd361b62739646ca82e1fb9fb0dc02907bb5e459fd42655d4218b3d78a60c5cc
USER root
RUN cd "${HOME}" \
 && sed -i 's/\.return_code\b/.rc/g' \
      roles/installer/tasks/initialize_django.yml \
      roles/installer/tasks/drain_control_nodes.yml \
      roles/restore/tasks/init.yml \
 && ! grep -rn 'return_code' roles \
 && test "$(grep -c 'cat {{ backup_dir }}/tower.db |' roles/restore/tasks/postgres.yml)" = 1 \
 && sed -i 's#cat {{ backup_dir }}/tower.db | \(.*\) {{ pg_restore }}$#\1 {{ pg_restore }} < {{ backup_dir }}/tower.db#' \
      roles/restore/tasks/postgres.yml \
 && grep -q '{{ pg_restore }} < {{ backup_dir }}/tower.db$' roles/restore/tasks/postgres.yml
USER 1001
EOF
```

```bash
sudo podman build -t localhost/ascender-operator:25.7.1-rc -f Containerfile .
sudo podman save localhost/ascender-operator:25.7.1-rc | sudo k3s ctr images import -
sudo k3s ctr images ls | grep ascender-operator
```

- digest는 `25.7.1` 태그가 2026-12-22에 가리키던 값입니다. 태그는 바뀔 수 있으므로 digest로 받습니다.
- `return_code`가 남거나 복원 명령 줄이 예상과 다르면 build가 실패합니다. 원본 구조가 달라졌다는 뜻이므로 고친 이미지를 쓰지 말고 릴리스 상태를 다시 확인합니다.
- 노드가 여러 대이면 모든 노드에 이미지를 넣거나 사설 레지스트리에 올립니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. Operator 설치

```bash
cat > kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - github.com/ctrliq/ascender-operator/config/default?ref=25.7.1
images:
  - name: ghcr.io/ctrliq/ascender-operator
    newName: localhost/ascender-operator
    newTag: 25.7.1-rc
namespace: ascender
EOF
```

```bash
sudo k3s kubectl create namespace ascender
sudo k3s kubectl apply -k .
sudo k3s kubectl -n ascender rollout status deployment/ascender-operator-controller-manager --timeout=5m
```

`ImagePullBackOff`가 보이면 4절의 이미지 이름·태그와 `kustomization.yaml`의 `newName`·`newTag`가 같은지 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 인증서와 비밀값 만들기

### TLS 인증서

조직의 CA에서 발급한 인증서가 있으면 그것을 `tls.crt`·`tls.key`로 둡니다. 시험용으로는 자체 서명 인증서를 만듭니다.

```bash
( umask 077; openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
    -keyout tls.key -out tls.crt -subj '/CN=ascender.example.com' \
    -addext 'subjectAltName=DNS:ascender.example.com' )
sudo k3s kubectl -n ascender create secret tls ascender-tls --cert=tls.crt --key=tls.key
```

### 관리자 비밀번호와 암호화 키

값을 명령 인자에 넣지 않고 표준 입력으로 넘깁니다. Secret 이름은 `<리소스 이름>-admin-password`, `<리소스 이름>-secret-key` 형식이며 이 문서의 리소스 이름은 `ascender`입니다.

```bash
read -rsp 'Ascender admin password: ' PW; echo
printf '%s' "$PW" | sudo k3s kubectl -n ascender create secret generic ascender-admin-password \
  --from-file=password=/dev/stdin
unset PW

openssl rand -hex 32 | tr -d '\n' | sudo k3s kubectl -n ascender create secret generic ascender-secret-key \
  --from-file=secret_key=/dev/stdin
```

`ascender-secret-key`는 데이터베이스 안의 자격증명을 암호화하는 키입니다. 잃으면 DB 백업이 있어도 자격증명을 되살릴 수 없으므로 [9절](#9-백업)대로 따로 보관합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. Ascender 배포

```bash
cat > ascender.yaml <<'EOF'
apiVersion: ascender.ansible.com/v1beta1
kind: Ascender
metadata:
  name: ascender
  namespace: ascender
spec:
  service_type: ClusterIP
  ingress_type: ingress
  ingress_class_name: traefik
  ingress_hosts:
    - hostname: ascender.example.com
      tls_secret: ascender-tls
  postgres_data_volume_init: true
  extra_settings:
    - setting: CSRF_TRUSTED_ORIGINS
      value:
        - https://ascender.example.com
EOF
sudo k3s kubectl apply -f ascender.yaml
```

| 필드                        | 뜻                                                                                   |
|-----------------------------|--------------------------------------------------------------------------------------|
| `ingress_type: ingress`     | Ingress를 만듦. 지정하지 않으면 바깥에서 접속할 길이 없음                            |
| `ingress_hosts`             | 접속 이름과 TLS Secret                                                               |
| `postgres_data_volume_init` | DB 볼륨 소유자를 초기화(`chown 26:0`). k3s `local-path` 볼륨은 root 소유로 생겨 필요 |
| `admin_user`                | 생략하면 `admin`                                                                     |
| `extra_settings`            | `CSRF_TRUSTED_ORIGINS`에 브라우저로 접속할 `https` 주소를 넣음                       |

`CSRF_TRUSTED_ORIGINS`를 넣는 이유: TLS를 Traefik에서 끝내면 Ascender는 요청을 HTTP로 보는데, 25.7.1 기본값에는 프록시의 HTTPS 표시를 믿는 설정(`SECURE_PROXY_SSL_HEADER`)이 없고 신뢰 출처 목록도 비어 있습니다. 이 상태에서는 브라우저의 로그인 같은 `POST`가 CSRF 검사에서 거부될 수 있습니다. 소스와 Django 문서로 판단해 넣은 값이며, 이 값이 없을 때 로그인이 거부되는지는 시험하지 않았습니다. 공식 설치 프로그램도 이 값을 넣습니다. 접속 이름을 바꾸면 함께 바꿉니다.

진행은 Operator 로그로 봅니다. 처음에는 이미지를 받느라 몇 분 걸립니다.

```bash
sudo k3s kubectl -n ascender logs -f deployment/ascender-operator-controller-manager -c ascender-manager
sudo k3s kubectl -n ascender get pods      # web·task·postgres가 Running
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 검증

서버에서 이름이 풀리도록 DNS를 등록합니다. 시험이면 `/etc/hosts`에 `<서버 IP> ascender.example.com`을 넣습니다. 자체 서명 인증서는 `--cacert tls.crt`, 조직 CA 인증서를 쓰면 `--cacert <CA 인증서>`로 검증합니다(`-k`로 검증을 끄지 않습니다).

```bash
curl --cacert tls.crt https://ascender.example.com/api/v2/ping/     # 판 번호와 instance 목록
curl --cacert tls.crt -u admin https://ascender.example.com/api/v2/me/   # 비밀번호를 물음
```

| 순서 | 확인               | 기대 결과                                      |
|------|--------------------|------------------------------------------------|
| 1    | Pod 상태           | 모두 `Running`, 재시작이 늘지 않음             |
| 2    | `ping`             | HTTP 200, `version`이 25.7.1                   |
| 3    | `me`               | `"username": "admin"` (401이면 10절)           |
| 4    | 다른 PC의 브라우저 | `https://ascender.example.com` 로그인 화면     |
| 5    | 다른 PC에서 포트   | 443만 연결됨. 22·80·6443·10250은 정책대로 차단 |

[⬆ 목차로 돌아가기](#목차)

---

## 9. 백업

Operator의 백업 리소스는 DB dump와 사용자 정의 리소스 설정, `secret_key`·관리자 비밀번호 Secret을 클러스터의 볼륨(PVC)에 저장합니다.

```yaml
apiVersion: ascender.ansible.com/v1beta1
kind: AscenderBackup
metadata:
  name: ascender-backup-20261222
  namespace: ascender
spec:
  deployment_name: ascender
```

- 시험 관찰에서는 약 1분에 끝났습니다. `sudo k3s kubectl -n ascender get ascenderbackup <이름> -o yaml`의 상태를 확인합니다.
- 백업이 같은 서버의 디스크에 남으므로 서버 밖으로 복사합니다. 백업에는 암호화 키가 들어 있어 접근 권한을 좁힙니다.
- 복원은 `AscenderRestore` 리소스를 씁니다. **복원을 시험해 보기 전에는 백업이 있다고 보지 않습니다.**

### 복원

아래 순서는 k3s 단일 노드, 같은 클러스터, 같은 판(25.7.1)에서 네임스페이스를 지운 뒤 되살린 시험 한 번의 관찰입니다. 이 문서의 명령과 YAML을 그대로 실행해 확인한 것은 아닙니다. **네임스페이스를 지우면 DB와 백업 PVC가 함께 사라지므로** 운영 서버에서 연습하지 않습니다.

1. 백업의 `status.backupDirectory`를 적고, 그 디렉터리의 파일 3개(`awx_object`, `secrets.yml`, `tower.db`)를 서버 밖에 복사했는지 확인합니다. `ascender.yaml`도 보관합니다.
2. Operator가 켜진 상태에서 `AscenderBackup`, `Ascender`, 네임스페이스 순으로 삭제합니다. 시험에서는 멈춤 없이 17초에 끝났습니다.
3. [5절](#5-operator-설치)대로 네임스페이스와 Operator만 다시 만듭니다. `Ascender` 리소스와 [6절](#6-인증서와-비밀값-만들기)의 비밀값은 만들지 않습니다. 백업에 Ingress TLS Secret까지 들어 있습니다.
4. 새 PVC를 만들고 백업 디렉터리째 파일 3개를 넣습니다. 넣는 방법은 저장소 종류에 따라 다릅니다(예: PVC를 mount한 임시 Pod에 `kubectl cp`). 넣은 뒤 디렉터리째 소유자를 `26:0`으로, 디렉터리 권한을 `700`으로 맞춥니다. 복원 Pod는 PostgreSQL 계정(UID 26)으로 읽으며, `secrets.yml`·`awx_object`는 권한이 `600`이라 소유자가 다르면 읽지 못할 수 있습니다(소유자를 바꾸지 않은 경우는 시험하지 않음).
5. `AscenderRestore`를 적용합니다. `backup_dir`은 복원 Pod에서 보이는 경로이며 PVC는 `/backups`에 mount됩니다.

```yaml
apiVersion: ascender.ansible.com/v1beta1
kind: AscenderRestore
metadata:
  name: ascender-restore
  namespace: ascender
spec:
  deployment_name: ascender
  backup_pvc: <백업 파일을 넣은 PVC 이름>
  backup_dir: /backups/<백업 디렉터리 이름>
```

시험 결과([4절](#4-operator-이미지-고치기)의 두 수정을 넣은 이미지, 덤프 약 2MB의 작은 DB, 이미지를 이미 받아 둔 상태):

| 항목            | 관찰                                                            |
|-----------------|-----------------------------------------------------------------|
| 걸린 시간       | 복원 1분 21초, 삭제 시작부터 API가 200을 돌려줄 때까지 2분 22초 |
| 되살아난 것     | 조직·팀·사용자·자격증명·템플릿·승인 흐름·팀 권한·실행 기록      |
| 백업 뒤 추가분  | 되살아나지 않음                                                 |
| 저장된 자격증명 | 그 자격증명으로 작업 1건 성공                                   |

- 복원된 `Ascender` 리소스에는 `secret_key_secret`, `postgres_configuration_secret`, `broadcast_websocket_secret`이 추가되어 원래 `ascender.yaml`과 차이가 납니다. 25.7.1 Operator 코드에서는 이 필드가 없어도 기본 이름의 Secret이 있으면 그것을 씁니다(원래 정의를 다시 적용해 보지는 않았습니다).
- 복원에 쓴 PVC에는 암호화 키가 든 평문 백업이 남습니다. 복원을 확인한 뒤 지웁니다.
- 공식 이미지나 `return_code`만 고친 이미지의 복원은 이 시험에서 확인하지 않았습니다. [ascender-operator#85](https://github.com/ctrliq/ascender-operator/issues/85)은 1.9MB 덤프에서 4번 모두 141이 났고 0.9MB 덤프는 통과했다고 보고합니다. 덤프에 따라 달라지므로 한 번 통과했다고 고치지 않은 이미지를 믿지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 문제 해결

| 증상                                                  | 원인                                   | 조치                                                |
|-------------------------------------------------------|----------------------------------------|-----------------------------------------------------|
| Pod는 정상인데 `admin` 로그인 401, Operator 로그 실패 | 고치지 않은 25.7.1 Operator 이미지     | 4·5절의 이미지를 쓰는지 `describe pod`로 확인       |
| 복원이 rc 141로 실패하고 반복됨                       | 고치지 않은 복원 명령 줄(#85)          | [4절](#4-operator-이미지-고치기)의 이미지를 사용    |
| Operator `ImagePullBackOff`                           | 가져온 이미지 이름·태그 불일치         | `k3s ctr images ls`와 `kustomization.yaml` 대조     |
| PostgreSQL Pod가 권한 오류로 재시작                   | 볼륨이 root 소유                       | `postgres_data_volume_init: true`                   |
| 443 접속 안 됨                                        | Ingress 미생성, TLS Secret 이름 불일치 | `kubectl -n ascender get ingress`, Secret 이름 확인 |
| 브라우저 로그인이 403 (CSRF)                          | 신뢰 출처에 접속 주소가 없음           | 7절의 `CSRF_TRUSTED_ORIGINS` 확인                   |
| Pod가 `Pending`                                       | CPU·메모리·디스크 부족                 | `kubectl -n ascender describe pod <이름>`           |

```bash
sudo k3s kubectl -n ascender describe ascender ascender    # 상태 조건
sudo k3s kubectl -n ascender get events --sort-by=.lastTimestamp | tail -20
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 제거

```bash
sudo k3s kubectl -n ascender delete ascender ascender     # Deployment·StatefulSet 삭제
```

PVC(DB 데이터)와 Secret은 남습니다. 서버 전체를 비우려면 k3s를 제거합니다. **클러스터의 모든 데이터가 지워지므로** 백업을 서버 밖에 둔 뒤 실행합니다.

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 공식 설치 프로그램

CIQ의 [ascender-install](https://github.com/ctrliq/ascender-install)은 설정 파일을 만들고(`./config_vars.sh`) 실행하면(`./setup.sh`) k3s 설치부터 Ascender 배포까지 Ansible로 처리합니다. `k8s_platform: k3s`, `kube_install: true`를 씁니다.

- 공식 문서는 k3s 설치를 운영용이 아니라 시험용(sandbox)으로 안내합니다.
- `firewalld`는 기본으로 중지·비활성화합니다. 유지하려면 `firewalld_disable: false`를 둡니다.
- 25.7.1 설치 프로그램은 같은 25.7.1 Operator 이미지를 받으므로 4절의 결함이 그대로 나타날 수 있습니다. 설치 코드를 읽고 판단한 것이며 실행해 확인하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Ascender 저장소: [github.com/ctrliq/ascender](https://github.com/ctrliq/ascender) — ★★★☆☆
- Ascender Operator 저장소와 문서: [github.com/ctrliq/ascender-operator](https://github.com/ctrliq/ascender-operator/tree/25.7.1/docs) — ★★★☆☆
- 설치 프로그램 k3s 안내: [docs/installation/k3s](https://github.com/ctrliq/ascender-install/tree/25.7.1/docs/installation/k3s) — ★★★☆☆
- k3s Secrets Encryption: [docs.k3s.io/security/secrets-encryption](https://docs.k3s.io/security/secrets-encryption) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-22

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
