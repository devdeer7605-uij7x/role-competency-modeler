# 岗位能力模型生成器

English primary — [README.md](./README.md)

## 能力

根据岗位任务、利益相关方和层级范围，生成 5–9 项能力、等级描述、可观察指标、证据来源和发展动作。
优先使用工作现实语言，避免抽象人格标签。

## 安装与参数

```bash
npx skills add <github-user>/<repo> --skill role-competency-modeler
```

`lang` 默认 `en`；`levels` 支持 3、4、5；`detail` 支持 core、full。

## 边界

不编造人格特质，不把模型单独用于晋升、薪酬或淘汰决策。正式采用前需要业务方校准。

## 示例

查看 [samples/demo.md](./samples/demo.md)。

## 许可

MIT 许可，详见 [LICENSE](./LICENSE)。
