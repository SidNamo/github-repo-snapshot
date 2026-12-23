# GitHub Repository Snapshot

[한국어](README.md) | [English](README.en.md)

여러 공개 저장소의 최신 소스를 GitHub Actions로 백업하는 자동화 프로젝트입니다. 별도 서버 없이 원본이 삭제되거나 비공개로 바뀌어도 마지막 소스를 보관합니다.

## 주요 기능

- 사용자·조직의 공개 저장소 자동 검색, 특정 저장소 지정
- HEAD 커밋이 바뀐 저장소만 새 스냅샷 생성
- 저장소마다 최신 스냅샷 최대 10개 유지
- 한 저장소가 실패해도 나머지를 계속 처리하고 실패 목록 기록

## 기술 스택

GitHub Actions, Bash, Git, GitHub CLI

## 진행도

- [x] 변경 감지, 보관 개수 관리, 실패 기록
- [x] 저장소마다 커밋·푸시해 대용량 작업의 실패 범위 축소

## TODO

- [ ] Git LFS와 서브모듈 백업
- [ ] 스크립트를 분리하고 자동 테스트 추가

이 저장소에서는 자동 예약이 꺼져 있습니다. 사용하려면 워크플로의 `schedule` 주석을 해제하고 `repos.txt`를 작성하세요.

## 디렉터리 구조

```text
github-repo-snapshot/
├── .github/workflows/sync.yml
├── repos.txt
├── fork-repositories/
│   └── {owner}/
│       └── {repository}/
│           └── {YYYYMMDDTHHMMSSZ}-{full-commit-sha}/
│               └── 백업/
├── README.md
├── README.en.md
└── LICENSE
```

스냅샷의 `백업/` 폴더에는 해당 시점의 파일이 저장되며, 원본 `.git` 디렉터리는 포함하지 않습니다. 날짜는 UTC이고 커밋 식별자에는 원본의 전체 SHA를 사용합니다.

## 설정

### 1. 백업 대상: `repos.txt`

```text
# sidnamo 계정의 모든 공개 저장소
sidnamo

# 특정 저장소만 지정할 때의 형식
# SidNamo/github-repo-snapshot
```

한 줄에 하나씩 적습니다. 빈 줄과 `#` 주석은 무시합니다. 관리 저장소 자기 자신(`SidNamo/github-repo-snapshot`)은 스크립트에서 제외됩니다. 개인 계정은 본인 소유 공개 저장소를, 조직은 공개 저장소를 조회합니다.

### 2. 최대 보관 수: `.github/workflows/sync.yml`

```yaml
env:
  MAX_BACKUPS: "10"
```

새 백업을 만든 뒤 오래된 스냅샷 폴더를 삭제해 프로젝트별로 최대 `MAX_BACKUPS`개를 유지합니다. 이는 현재 파일 트리 기준이며, 과거 Git 커밋에 포함된 파일 데이터까지 즉시 제거하는 것은 아닙니다.

### 3. 실행 주기

```yaml
on:
  schedule:
    - cron: '17 * * * *'
  workflow_dispatch:
```

이 저장소에서는 예약이 주석 처리되어 있습니다. 주석을 해제하면 매시간 17분에 실행됩니다. 한국 시간(KST)에서도 매시간 17분이며, GitHub의 예약 실행은 지연되거나 누락될 수 있습니다.

### 4. 권한

Workflow는 해당 저장소에 백업 파일을 커밋하고 푸시하므로 다음 권한을 사용합니다.

```yaml
permissions:
  contents: write
```

기본 `GITHUB_TOKEN`을 이용합니다. 브랜치 보호 규칙이나 저장소 설정이 Push를 제한하는 경우 별도 조치가 필요합니다.

## 실행 방법

- **자동:** 기본 브랜치에 `sync.yml`이 있고 Actions가 활성화되어 있으면 예약 실행
- **수동:** [Actions 페이지](https://github.com/SidNamo/github-repo-snapshot/actions) → **Hourly Repository Backup** → **Run workflow**

### 백업 처리 과정

1. `repos.txt`를 읽고 공개 저장소 목록을 조회합니다.
2. 각 저장소의 기본 브랜치 HEAD 커밋을 확인합니다.
3. 최근 스냅샷의 SHA와 같으면 건너뜁니다.
4. 다르면 소스코드를 내려받아 새 날짜·SHA 폴더에 복사합니다.
5. 오래된 스냅샷을 정리하고 저장소마다 커밋·푸시합니다.

한 프로젝트가 실패해도 다른 프로젝트는 계속 처리합니다. 어떤 저장소의 Git Push가 실패하면 그 저장소의 새 스냅샷만 반영되지 않습니다. 실패가 하나라도 있으면 Workflow 결과가 실패로 표시될 수 있습니다.

## 주의 사항

- 기본 브랜치의 최신 소스코드만 백업합니다. 원본 Git 이력 전체, 다른 브랜치, Git LFS 실제 객체, Submodule 내부 파일, Release 첨부파일 등은 별도로 수집하지 않습니다.
- 원본에서 파일을 삭제하면 **새 스냅샷**에는 해당 파일이 없지만, 이전 스냅샷은 보관 정책에 따라 남습니다.
- 원본 저장소가 삭제되거나 비공개로 전환되어 목록에서 빠져도 기존 백업 폴더는 자동 삭제되지 않습니다.
- GitHub 저장소 크기·파일 크기·Actions 실행 시간 제한이 적용됩니다.
- GitHub는 활동이 없는 공개 저장소의 예약 워크플로를 비활성화할 수 있습니다. 주기적으로 Actions 실행 이력을 확인하세요.
- 복사한 프로젝트의 저작권 및 라이선스는 해당 원저작자에게 있습니다. 이 저장소의 MIT 라이선스가 백업 대상 코드까지 일괄적으로 재라이선스하지는 않습니다.

## 라이선스

백업 자동화 프로젝트 자체는 [MIT License](LICENSE)로 배포됩니다. 백업 대상 코드는 각 원본 저장소의 라이선스를 따릅니다.

Copyright © 2026 sidnamo
