# Root 패스워드 복구

## 목차

| 섹션                                                                                                                                                                                            |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [사전 확인: SELinux 상태](#사전-확인-selinux-상태) / [CentOS 5 (EOL: 2017-03)](#centos-5-eol-2017-03) / [CentOS 7 (EOL: 2024-06)](#centos-7-eol-2024-06)                                        |
| [Rocky Linux 9 / Rocky Linux 10](#rocky-linux-9--rocky-linux-10) / [Ubuntu 14.04 / 16.04 / 18.04 / 20.04 / 22.04 / 24.04](#ubuntu-1404--1604--1804--2004--2204--2404) / [요약 비교](#요약-비교) |
| [주의사항](#주의사항)                                                                                                                                                                           |

---


각 OS별 root 패스워드 분실 시 복구 절차.
모든 작업은 물리 콘솔 또는 IPMI/iLO/iDRAC 등 원격 콘솔 접근이 필요합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 사전 확인: SELinux 상태

RHEL 계열(CentOS, Rocky)은 복구 전 SELinux 상태를 알아두면 좋습니다.
정상 부팅이 가능한 상태라면 아래 명령으로 확인합니다.

```bash
getenforce          # Enforcing / Permissive / Disabled
sestatus            # 상세 정보
cat /etc/selinux/config  # 설정 파일 직접 확인
```

- `Enforcing` / `Permissive` → 복구 후 `touch /.autorelabel` 실행. Red Hat 공식 절차는 SELinux 모드 조건 없이 이 단계를 넣습니다.
- `Permissive`는 레이블이 틀려도 로그인은 되지만, 틀린 레이블이 남아 나중에 `Enforcing`으로 바꾸면 문제가 됩니다.
- `Disabled` → 레이블을 쓰지 않으므로 이번 복구에는 영향이 없습니다. 나중에 SELinux를 다시 켤 때는 전체 relabel이 필요합니다.

[⬆ 목차로 돌아가기](#목차)

---

## CentOS 5 (EOL: 2017-03)

GRUB Legacy 사용. EOL이므로 레거시 환경 유지보수 목적으로만 참고.

1. 부팅 시 GRUB 메뉴에서 커널 라인 선택 → `e` 키
2. `kernel` 줄 선택 → `e` 키로 편집
3. 줄 끝에 ` single` 추가 → Enter
4. `b` 키로 부팅
5. single user mode 진입 후:

```bash
passwd root
reboot
```

> **참고:** GRUB 자체에 패스워드가 걸려있으면 rescue CD로 부팅 필요.

[⬆ 목차로 돌아가기](#목차)

---

## CentOS 7 (EOL: 2024-06)

GRUB2 + systemd 사용. single mode에서도 root 패스워드를 물어볼 수 있어 `rd.break` 방식 사용.

1. 부팅 시 GRUB 메뉴에서 커널 선택 → `e` 키
2. `linux16` (UEFI 환경이면 `linuxefi`) 줄 끝에서 `rhgb quiet` 삭제
3. 같은 줄 끝에 `rd.break` 추가
4. `Ctrl + x` 로 부팅
5. initramfs emergency shell 진입 후:

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel    # SELinux가 켜져 있으면 실행(Red Hat 공식 절차)
exit
exit
```

> **중요:** `passwd`가 새로 만든 `/etc/shadow`는 올바른 SELinux 레이블이 없습니다. SELinux enforcing에서 `touch /.autorelabel`을 빠뜨리면 새 비밀번호로 로그인할 수 없습니다.
> permissive도 틀린 레이블이 남으므로 relabel을 권장합니다. 다음 부팅의 relabel은 디스크가 크면 오래 걸리고, 끝나면 자동으로 다시 부팅됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## Rocky Linux 9 / Rocky Linux 10

GRUB2 + systemd. CentOS 7과 동일한 `rd.break` 방식.

> Rocky 10은 기본 SELinux enforcing.

🟡 RHEL 10은 `rd.break`로 들어간 initramfs 셸에 `chroot` 명령이 없다는 Red Hat 문서가 있습니다([7121729](https://access.redhat.com/solutions/7121729), 2026-12-22 확인. Rocky 10은 확인하지 않았습니다). `chroot`가 없으면 다시 부팅해 `linux` 줄 끝에 `rd.break` 대신 `rw init=/bin/bash`를 넣고 `passwd root` → `touch /.autorelabel` → `sync` → `reboot -f` 순서로 진행합니다.

1. 부팅 시 GRUB 메뉴에서 커널 선택 → `e` 키
2. `linux`로 시작하는 줄 끝에서 `rhgb quiet` 삭제 (RHEL 8 이후 BLS 항목은 BIOS·UEFI 모두 `linux` 키를 사용. `linuxefi`·`linux16`은 CentOS 7 같은 이전 GRUB 설정에서 보임)
3. 같은 줄 끝에 `rd.break` 추가
4. `Ctrl + x` 로 부팅
5. initramfs emergency shell 진입 후:

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel    # SELinux가 켜져 있으면 실행(Red Hat 공식 절차)
exit
exit
```

> **중요:** `passwd`가 새로 만든 `/etc/shadow`는 올바른 SELinux 레이블이 없습니다. SELinux enforcing에서 `touch /.autorelabel`을 빠뜨리면 새 비밀번호로 로그인할 수 없습니다.
> permissive도 틀린 레이블이 남으므로 relabel을 권장합니다. 다음 부팅의 relabel은 디스크가 크면 오래 걸리고, 끝나면 자동으로 다시 부팅됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## Ubuntu 14.04 / 16.04 / 18.04 / 20.04 / 22.04 / 24.04

모든 버전 동일한 절차. GRUB2 사용.

| 버전  | Init System | 비고                                                   |
|-------|-------------|--------------------------------------------------------|
| 14.04 | Upstart     | EOL (2019-04)                                          |
| 16.04 | systemd     | EOL (2021-04, ESM 2026-05 종료, Legacy add-on 2031-05) |
| 18.04 | systemd     | EOL (2023-05, ESM 2028-05)                             |
| 20.04 | systemd     | EOL (2025-05, ESM 2030-05)                             |
| 22.04 | systemd     | LTS (2027-05까지)                                      |
| 24.04 | systemd     | LTS (2029-05까지)                                      |

1. 부팅 시 GRUB 메뉴에서 커널 선택 → `e` 키
2. `linux` 줄에서 `ro`를 `rw init=/bin/bash`로 바꾸고, `quiet splash`가 있으면 삭제
3. `Ctrl + x` 로 부팅
4. root shell 진입 후:

```bash
passwd root
sync
reboot -f
```

> Ubuntu는 SELinux를 사용하지 않으므로 relabel 불필요.

[⬆ 목차로 돌아가기](#목차)

---

## 요약 비교

| OS             | Bootloader  | 핵심 파라미터       | SELinux relabel                     |
|----------------|-------------|---------------------|-------------------------------------|
| CentOS 5       | GRUB Legacy | `single`            | 불필요                              |
| CentOS 7       | GRUB2       | `rd.break`          | `touch /.autorelabel`(SELinux 켜짐) |
| Rocky 9        | GRUB2       | `rd.break`          | `touch /.autorelabel`(SELinux 켜짐) |
| Rocky 10       | GRUB2       | `rd.break`          | `touch /.autorelabel`(SELinux 켜짐) |
| Ubuntu 전 버전 | GRUB2       | `rw init=/bin/bash` | 불필요                              |

[⬆ 목차로 돌아가기](#목차)

---

## 주의사항

- GRUB에 패스워드가 설정된 경우 → rescue/live CD 부팅 후 chroot로 복구
- 디스크 암호화(LUKS) 환경 → 암호화 패스프레이즈 없으면 복구 불가
- 클라우드 VM(AWS, GCP 등) → 직렬 콘솔(EC2 Serial Console, GCP 직렬 콘솔 등)이 켜져 있으면 그것을 쓰고, 없으면 rescue mode 또는 디스크 분리 후 다른 VM에 마운트하여 복구


---

## 참고 자료

- Red Hat Documentation - Root Password Reset (RHEL 9, Managing users and groups 장): [docs.redhat.com](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups_configuring-basic-system-settings) — ★★★☆☆
- Red Hat Documentation - Resetting the forgotten root password on boot (RHEL 9, Configuring basic system settings): [docs.redhat.com](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/configuring_basic_system_settings/index) — ★★★☆☆ (확인일 2026-12-21, "Enable the SELinux relabeling process on the next system boot: `touch /.autorelabel`" 단계를 SELinux 모드 조건 없이 안내)
- Ubuntu release cycle: [ubuntu.com/about/release-cycle](https://ubuntu.com/about/release-cycle) — ★★★☆☆
- UAPI Group Boot Loader Specification (Type #1 항목의 `linux` 키): [uapi-group.org](https://uapi-group.org/specifications/specs/boot_loader_specification/) — ★★★☆☆ (확인일 2026-11-16)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-28

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
