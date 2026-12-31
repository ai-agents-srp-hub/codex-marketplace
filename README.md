# Codex Marketplace (`codex-marketplace`)

`https://github.com/ai-agents-srp-hub` Organization에서 제공하는 **OpenAI Codex** 전용 플러그인 마켓플레이스 저장소입니다.

## 등록된 플러그인 목록

| 플러그인 | 버전 | 설명 | 저장소 |
| :--- | :---: | :--- | :--- |
| `codex-plugin-merge-request-pipeline` | `1.2.2` | GitHub/GitLab PR·MR을 작업 브랜치에서 `develop`, `main`까지 순차 생성하고 병합 감지 후 브랜치를 Fast-Forward로 현행화하는 플러그인 | [codex-plugin-merge-request-pipeline](https://github.com/ai-agents-srp-hub/codex-plugin-merge-request-pipeline) |

| `codex-plugin-docs-governance` | `1.0.0` | `STD-DOC-001` 표준 기반 프로젝트 문서(`docs/`)·통합 Wiki·이슈 거버넌스 통합 오케스트레이터 및 내용별 6개 전문 스킬 번들 | [codex-plugin-docs-governance](https://github.com/ai-agents-srp-hub/codex-plugin-docs-governance) |

## 사용 방법

### 1. 마켓플레이스 등록

OpenAI Codex CLI에서 아래 명령으로 마켓플레이스를 등록합니다.

```bash
codex plugin marketplace add ai-agents-srp-hub/codex-marketplace
```

특정 브랜치를 지정하려면 `--ref` 옵션을 사용합니다.

```bash
codex plugin marketplace add ai-agents-srp-hub/codex-marketplace --ref main
```

### 2. 마켓플레이스 조회 및 갱신

```bash
codex plugin marketplace list
codex plugin marketplace upgrade
```

## 매니페스트 규격 참고

- 탐색 경로: `.agents/plugins/marketplace.json`
- 외부 Git 저장소 참조 방식: Codex 플러그인 로더(`codex-rs/core-plugins`) 규격에 따라 `source.source`는 `"url"`, `source.url`은 `https://github.com/ai-agents-srp-hub/<repo>.git` 형식을 사용합니다.

## 라이선스

[Apache License 2.0](./LICENSE)
