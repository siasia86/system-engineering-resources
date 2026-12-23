# Rust 기초 가이드
<!-- reference: _reference/rust_official_notes.md -->

Rust를 처음 쓰는 사람이 작은 "할 일 목록" 명령행 프로그램을 처음부터 끝까지 만들면서 기본을 익히는 문서입니다. 다른 언어 경험이나 특정 직무를 전제하지 않습니다. 먼저 [설치 가이드](rust_install.md)를 끝냅니다. 낱말이 낯설면 [Rust 개념](rust_concepts.md)을 함께 봅니다.

> 3~6절의 코드와 8절의 오류 출력은 공식 `rust:1.100-slim` 이미지(rustc 1.100.0, edition 2024)에서 빌드·실행해 확인했습니다. 외부 크레이트는 쓰지 않습니다.

## 목차

| 단계   | 섹션                                                                                                                                              |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| 시작   | [1. 첫 프로젝트](#1-첫-프로젝트) / [2. 꼭 알아야 할 문법](#2-꼭-알아야-할-문법)                                                                   |
| 실습   | [3. 인수 받기](#3-인수-받기) / [4. 구조체와 열거형](#4-구조체와-열거형) / [5. 파일에 저장하기](#5-파일에-저장하기) / [6. 시험 작성](#6-시험-작성) |
| 마무리 | [7. 배포용으로 빌드](#7-배포용으로-빌드) / [8. 컴파일 오류 읽기](#8-컴파일-오류-읽기) / [9. 다음 단계](#9-다음-단계)                              |

---

## 1. 첫 프로젝트

```bash
cargo new todo_app && cd todo_app
```

만들어지는 파일은 다음과 같습니다(`.gitignore`와 Git 저장소도 함께 만들어집니다. 이미 Git 저장소 안이면 저장소는 새로 만들지 않습니다).

```text
todo_app/
├── Cargo.toml      # package name, version, dependencies
└── src/
    └── main.rs     # program entry point
```

`src/main.rs`에는 이미 실행되는 코드가 들어 있습니다.

```rust
fn main() {
    println!("Hello, world!");
}
```

```bash
cargo run
```

| 명령                    | 하는 일                             |
|-------------------------|-------------------------------------|
| `cargo run`             | 빌드하고 실행                       |
| `cargo check`           | 실행 파일을 만들지 않고 오류만 확인 |
| `cargo build --release` | 최적화해서 빌드                     |
| `cargo test`            | 시험 실행                           |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 꼭 알아야 할 문법

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b // 끝에 ;가 없으면 이 값이 반환값
}

fn main() {
    let fixed = 10;            // 기본은 바꿀 수 없는 변수
    let mut count = 0;         // mut를 붙여야 바꿀 수 있음
    count += 1;

    let title: String = String::from("우유"); // 늘릴 수 있는 문자열
    let word: &str = "사기";                  // 고정 문자열을 빌려 씀

    if add(fixed, count) > 10 {
        println!("{title} {word}");
    }

    for number in 1..=3 {
        println!("{number}");
    }
}
```

| 문법                | 뜻                                                 |
|---------------------|----------------------------------------------------|
| `let` / `let mut`   | 바꿀 수 없는 / 바꿀 수 있는 변수                   |
| `i32`, `u64`, `f64` | 부호 있는 32비트 정수, 부호 없는 64비트 정수, 실수 |
| `bool`, `char`      | 참·거짓, 문자 하나                                 |
| `String` / `&str`   | 소유하는 문자열 / 빌려 보는 문자열                 |
| `Vec<T>`            | 늘어나는 목록                                      |
| `println!`          | `!`가 붙으면 함수가 아니라 macro                   |

더 자세한 문법은 [Rust 기초 문법](rust_basics.md)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 인수 받기

만들 프로그램은 `add`, `list`, `done` 명령을 받습니다. 먼저 인수를 그대로 받아 봅니다. `src/main.rs`를 아래로 바꿉니다.

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().skip(1).collect();

    if args.is_empty() {
        println!("사용법: todo_app add <내용> | list");
    } else {
        println!("받은 명령: {}", args.join(" "));
    }
}
```

```bash
cargo run -- add 우유 사기
```

```text
받은 명령: add 우유 사기
```

- `--` 뒤의 값이 프로그램에 전달됩니다.
- `env::args()`의 첫 값은 프로그램 이름이므로 `skip(1)`로 건너뜁니다.
- `Vec<String>`은 문자열의 목록이고, `collect()`는 차례로 나오는 값을 목록으로 모읍니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 구조체와 열거형

할 일은 구조체(`struct`), 명령의 종류는 열거형(`enum`)으로 표현합니다.

```rust
use std::env;

struct Task {
    title: String,
    done: bool,
}

enum Command {
    Add(String),
    List,
    Help,
}

fn parse_command(args: &[String]) -> Command {
    match args {
        [cmd] if cmd == "list" => Command::List,
        [cmd, rest @ ..] if cmd == "add" && !rest.is_empty() => Command::Add(rest.join(" ")),
        _ => Command::Help,
    }
}

fn print_tasks(tasks: &[Task]) {
    for (index, task) in tasks.iter().enumerate() {
        let mark = if task.done { "x" } else { " " };
        println!("{}. [{mark}] {}", index + 1, task.title);
    }
}

fn main() {
    let args: Vec<String> = env::args().skip(1).collect();
    let mut tasks = vec![Task {
        title: String::from("Rust 설치"),
        done: true,
    }];

    match parse_command(&args) {
        Command::Add(title) => {
            tasks.push(Task { title, done: false });
            print_tasks(&tasks);
        }
        Command::List => print_tasks(&tasks),
        Command::Help => println!("사용법: todo_app add <내용> | list"),
    }
}
```

```bash
cargo run -- add 우유 사기
```

```text
1. [x] Rust 설치
2. [ ] 우유 사기
```

| 코드               | 뜻                                               |
|--------------------|--------------------------------------------------|
| `Add(String)`      | 열거형의 한 갈래가 값을 함께 가질 수 있음        |
| `match`            | 모든 경우를 처리해야 컴파일됨. `_`는 나머지 전부 |
| `[cmd, rest @ ..]` | 첫 값과 나머지를 나눠 받는 패턴                  |
| `if cmd == "add"`  | 패턴에 덧붙인 조건                               |
| `&[Task]`          | 목록을 빌려 읽기만 함. 소유권은 `main`에 남음    |

아직 저장하지 않으므로 추가한 항목은 프로그램이 끝나면 사라집니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 파일에 저장하기

이제 `done` 명령과 파일 저장을 더하고, 코드를 둘로 나눕니다. 규칙(해석·변환)은 `src/lib.rs`, 입출력은 `src/main.rs`에 둡니다. 이렇게 나누면 규칙만 따로 시험할 수 있습니다.

`src/lib.rs`를 새로 만듭니다.

```rust
use std::fmt;

#[derive(Debug, PartialEq)]
pub struct Task {
    pub title: String,
    pub done: bool,
}

impl fmt::Display for Task {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        let mark = if self.done { "x" } else { " " };
        write!(f, "[{mark}] {}", self.title)
    }
}

#[derive(Debug, PartialEq)]
pub enum Command {
    Add(String),
    List,
    Done(usize),
    Help,
}

pub fn parse_command(args: &[String]) -> Result<Command, String> {
    match args {
        [] => Ok(Command::Help),
        [cmd] if cmd == "list" => Ok(Command::List),
        [cmd, rest @ ..] if cmd == "add" && !rest.is_empty() => {
            // 저장 형식이 한 줄에 하나이므로 줄 바꿈은 공백으로 바꾼다
            Ok(Command::Add(rest.join(" ").replace(['\r', '\n'], " ")))
        }
        [cmd, number] if cmd == "done" => number
            .parse()
            .map(Command::Done)
            .map_err(|_| format!("번호가 아닙니다: {number}")),
        _ => Err(format!("알 수 없는 명령입니다: {}", args.join(" "))),
    }
}

pub fn to_text(tasks: &[Task]) -> String {
    tasks
        .iter()
        .map(|task| format!("{}\t{}\n", u8::from(task.done), task.title))
        .collect()
}

pub fn from_text(text: &str) -> Result<Vec<Task>, String> {
    text.lines()
        .enumerate()
        .map(|(index, line)| match line.split_once('\t') {
            Some((flag @ ("0" | "1"), title)) => Ok(Task {
                title: title.to_string(),
                done: flag == "1",
            }),
            _ => Err(format!("{}번째 줄을 읽을 수 없습니다", index + 1)),
        })
        .collect()
}

pub fn mark_done(tasks: &mut [Task], number: usize) -> Result<(), String> {
    let task = number
        .checked_sub(1)
        .and_then(|index| tasks.get_mut(index))
        .ok_or_else(|| format!("{number}번 할 일이 없습니다"))?;
    task.done = true;
    Ok(())
}
```

`src/main.rs`는 아래로 바꿉니다.

```rust
use std::env;
use std::error::Error;
use std::fs;
use std::io::ErrorKind;
use std::process::ExitCode;

use todo_app::{Command, Task, from_text, mark_done, parse_command, to_text};

const FILE: &str = "todo.txt";

fn load() -> Result<Vec<Task>, Box<dyn Error>> {
    match fs::read_to_string(FILE) {
        Ok(text) => Ok(from_text(&text)?),
        // 처음 실행하면 파일이 없으므로 빈 목록으로 시작한다
        Err(error) if error.kind() == ErrorKind::NotFound => Ok(Vec::new()),
        Err(error) => Err(error.into()),
    }
}

fn run(args: &[String]) -> Result<(), Box<dyn Error>> {
    let command = parse_command(args)?;
    let mut tasks = load()?;

    match command {
        Command::Add(title) => {
            tasks.push(Task { title, done: false });
            fs::write(FILE, to_text(&tasks))?;
            println!("{}번으로 추가했습니다", tasks.len());
        }
        Command::Done(number) => {
            mark_done(&mut tasks, number)?;
            fs::write(FILE, to_text(&tasks))?;
            println!("{number}번을 끝냈습니다");
        }
        Command::List => {
            for (index, task) in tasks.iter().enumerate() {
                println!("{}. {task}", index + 1);
            }
        }
        Command::Help => println!("사용법: todo_app add <내용> | list | done <번호>"),
    }
    Ok(())
}

fn main() -> ExitCode {
    let args: Vec<String> = env::args().skip(1).collect();
    match run(&args) {
        Ok(()) => ExitCode::SUCCESS,
        Err(error) => {
            eprintln!("오류: {error}");
            ExitCode::FAILURE
        }
    }
}
```

```bash
cargo run -- add 우유 사기
```

```bash
cargo run -- add 책 반납
```

```bash
cargo run -- done 1
```

```bash
cargo run -- list
```

`list`의 결과입니다. 현재 폴더에 `todo.txt`가 생깁니다.

```text
1. [x] 우유 사기
2. [ ] 책 반납
```

| 코드                | 뜻                                                           |
|---------------------|--------------------------------------------------------------|
| `pub`               | 다른 파일(크레이트)에서 쓸 수 있게 공개                      |
| `use todo_app::...` | `lib.rs`의 내용을 가져옴. 이름은 `Cargo.toml`의 package 이름 |
| `impl fmt::Display` | `{task}`로 출력하는 방법을 정함                              |
| `Result<T, E>`      | 성공(`Ok`) 또는 실패(`Err`)                                  |
| `?`                 | 실패면 지금 함수에서 그 오류를 바로 돌려줌                   |
| `Box<dyn Error>`    | 종류가 다른 오류를 한 타입으로 받음                          |
| `&mut [Task]`       | 목록을 빌려 내용을 고침                                      |
| `checked_sub(1)`    | 0에서 1을 빼는 경우를 오류 없이 `None`으로 처리              |

실패하는 경우도 확인합니다.

```bash
cargo run -- done 9
```

`오류: 9번 할 일이 없습니다`가 나오고 종료 코드가 1입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 시험 작성

`src/lib.rs` 끝에 아래를 붙입니다.

```rust
#[cfg(test)]
mod tests {
    use super::*;

    fn args(words: &[&str]) -> Vec<String> {
        words.iter().map(|word| word.to_string()).collect()
    }

    #[test]
    fn add_joins_words() {
        let command = parse_command(&args(&["add", "우유", "사기"]));
        assert_eq!(command, Ok(Command::Add("우유 사기".to_string())));
    }

    #[test]
    fn done_needs_a_number() {
        assert!(parse_command(&args(&["done", "하나"])).is_err());
    }

    #[test]
    fn text_round_trip() {
        let tasks = vec![Task {
            title: "우유 사기".to_string(),
            done: true,
        }];
        assert_eq!(from_text(&to_text(&tasks)), Ok(tasks));
    }

    #[test]
    fn done_rejects_out_of_range() {
        let mut tasks = Vec::new();
        assert!(mark_done(&mut tasks, 0).is_err());
        assert!(mark_done(&mut tasks, 1).is_err());
    }
}
```

```bash
cargo test
```

```text
running 4 tests
test tests::add_joins_words ... ok
test tests::done_needs_a_number ... ok
test tests::done_rejects_out_of_range ... ok
test tests::text_round_trip ... ok

test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

- `#[cfg(test)]` 부분은 시험할 때만 컴파일됩니다.
- `assert_eq!`는 두 값이 같은지, `assert!`는 조건이 참인지 확인합니다. 비교하려고 타입에 `#[derive(Debug, PartialEq)]`를 붙였습니다.

시험 방법은 [테스트](rust_testing.md)에서 더 다룹니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 배포용으로 빌드

```bash
cargo build --release
```

결과물은 `target/release/todo_app`(Windows는 `.exe`)입니다. 내 PC의 어느 폴더에서나 쓰려면 설치합니다.

```bash
cargo install --path .
```

`~/.cargo/bin`에 복사되므로 `todo_app list`처럼 실행할 수 있습니다. 지울 때는 `cargo uninstall todo_app`입니다. 이 프로그램은 실행한 폴더의 `todo.txt`를 쓰므로 폴더마다 목록이 다릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 컴파일 오류 읽기

오류 메시지는 `error[번호]`, 위치, 원인 표시, `help` 순서로 읽습니다. `rustc --explain E0382`처럼 번호의 설명을 볼 수 있습니다. 초보가 자주 만나는 네 가지입니다.

### E0384: 바꿀 수 없는 변수를 바꿈

```text
error[E0384]: cannot assign twice to immutable variable `count`
 --> main.rs:3:5
  |
2 |     let count = 0;
  |         ----- first assignment to `count`
3 |     count += 1;
  |     ^^^^^^^^^^ cannot assign twice to immutable variable
  |
help: consider making this binding mutable
```

고치기: `let mut count = 0;`

### E0382: 넘겨준 값을 다시 씀

```text
error[E0382]: borrow of moved value: `title`
 --> main.rs:8:16
  |
6 |     let title = String::from("우유 사기");
  |         ----- move occurs because `title` has type `String`, which does not implement the `Copy` trait
7 |     show(title);
  |          ----- value moved here
8 |     println!("{title}");
  |                ^^^^^ value borrowed here after move
```

`show(title)`이 소유권을 가져갔습니다. 읽기만 하는 함수라면 `fn show(text: &str)`로 바꾸고 `show(&title)`로 빌려줍니다.

### E0502: 읽는 중에 고침

```text
error[E0502]: cannot borrow `list` as mutable because it is also borrowed as immutable
 --> main.rs:4:5
  |
3 |     let first = &list[0];
  |                  ---- immutable borrow occurs here
4 |     list.push(4);
  |     ^^^^^^^^^^^^ mutable borrow occurs here
5 |     println!("{first}");
  |                ----- immutable borrow later used here
```

`push`는 목록의 내용을 다른 메모리로 옮길 수 있어 `first`가 가리키는 곳이 사라질 수 있습니다. 값을 복사해 두거나(`let first = list[0];`) 읽기를 끝낸 뒤 고칩니다.

### E0308: 타입이 다름

```text
error[E0308]: mismatched types
 --> main.rs:1:26
  |
1 | fn double(value: i32) -> i32 {
  |    ------                ^^^ expected `i32`, found `()`
  |    |
  |    implicitly returns `()` as its body has no tail or `return` expression
2 |     value * 2;
  |              - help: remove this semicolon to return this value
```

마지막 줄의 `;`를 지우면 그 값이 반환됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 다음 단계

직접 더해 볼 과제입니다.

| 과제                         | 익히는 것                 |
|------------------------------|---------------------------|
| `remove <번호>` 명령         | `Vec::remove`, 오류 처리  |
| 남은 항목만 보는 `list` 옵션 | 반복자의 `filter`         |
| 저장 파일 경로를 환경 변수로 | `std::env::var`, `Option` |

| 더 읽을 문서                                 | 내용                          |
|----------------------------------------------|-------------------------------|
| [Rust 가이드](rust_guide.md)                 | 의존성, 품질 검사, 배포       |
| [소유권과 빌림](rust_ownership_borrowing.md) | 8절 오류의 원리               |
| [오류 처리](rust_error_handling.md)          | `Result`, `?`, 오류 타입 설계 |
| [CLI 도구 개발](rust_cli_tools.md)           | 인수 해석 크레이트 `clap`     |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- The Rust Programming Language: [doc.rust-lang.org/book](https://doc.rust-lang.org/book/) — ★★★☆☆
- Rust By Example: [doc.rust-lang.org/rust-by-example](https://doc.rust-lang.org/rust-by-example/) — ★★☆☆☆
- 표준 라이브러리: [doc.rust-lang.org/std](https://doc.rust-lang.org/std/) — ★★★☆☆
- 오류 번호 색인: [doc.rust-lang.org/error_codes](https://doc.rust-lang.org/error_codes/) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-23

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
