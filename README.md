# Role Competency Modeler

**Status:** Practical role capability model · **Audience:** L&D and people managers · **Default lang:** en

**中文简介：** 生成可观察的岗位能力模型 — 详见 [README.zh.md](./README.zh.md).

## Capabilities

| Capability | Notes |
|---|---|
| Role purpose | Why the role exists and what success looks like |
| Competency matrix | 5–9 competencies with level indicators |
| Evidence map | Work samples, observation, and artifacts |
| Development map | Learning actions per gap |

## Setup

```bash
npx skills add <github-user>/<repo> --skill role-competency-modeler
```

## Parameters

| Name | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `levels` | 3 · 4 · 5 | `3` |
| `detail` | core · full | `core` |

## Limits

Do not invent personality traits or use the model alone for promotion, pay, or termination.
Stakeholder calibration is required before formal adoption.

## Demo

See [samples/demo.md](./samples/demo.md).

## License

MIT. See [LICENSE](./LICENSE).
