# agent-skills

개인적으로 사용하는 에이전트 스킬을 여러 도구와 환경에서 재사용하기 위한 저장소입니다.

## 포함된 스킬

| 스킬 | 설명 |
| --- | --- |
| [`review-code-maintainability`](./skills/review-code-maintainability/README.md) | 코드 구조와 가독성, 책임 분리, 변경 비용을 중심으로 리뷰합니다. |
| [`commit-message-from-work`](./skills/commit-message-from-work/README.md) | 현재 작업을 사용자 언어의 Conventional Commit 메시지로 정리합니다. |
| [`react-fsd-lite`](./skills/react-fsd-lite/SKILL.md) | Vite React SPA와 Next.js App Router에서 숫자 레이어로 코드를 배치하고, 컴포넌트·훅·순수 함수·CSS의 책임과 재사용을 리뷰합니다. |
| [`spring-boot-conventions`](./skills/spring-boot-conventions/README.md) | Java/Spring Boot의 아키텍처, GraphQL/JPA, 트랜잭션, 코드 스타일과 테스트 규칙을 제공합니다. |
| [`nestjs-conventions`](./skills/nestjs-conventions/SKILL.md) | NestJS의 모듈·DI, 도메인 설계, GraphQL, MikroORM, 트랜잭션과 테스트 규칙을 제공합니다. |

## 설치

```bash
npx skills add git@github.com:twozero28/agent-skills.git -s react-fsd-lite
```

다른 스킬을 설치하려면 `-s` 뒤에 위 표의 스킬 이름을 넣습니다.

### React 스킬 사용 예시

> `$react-fsd-lite` 이번 PR에서 화면에 섞인 도메인 규칙과 중복 UI·CSS를 리뷰해줘. 기존 코드에서 재사용할 수 있는 위치와 가장 작은 수정안을 알려줘.

## 저장소 구조

```text
agent-skills/
├── README.md
└── skills/
    ├── commit-message-from-work/
    │   ├── README.md
    │   ├── SKILL.md
    │   └── agents/
    │       └── openai.yaml
    ├── nestjs-conventions/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    ├── react-fsd-lite/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    ├── review-code-maintainability/
    │   ├── README.md
    │   ├── SKILL.md
    │   └── agents/
    │       └── openai.yaml
    └── spring-boot-conventions/
        ├── README.md
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
```
