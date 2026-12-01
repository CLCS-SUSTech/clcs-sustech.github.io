# 第 13 周实验 · 三段论推理

当结论符合常识时，大模型是否更容易把论证判为有效？本实验使用 SemEval-2026 Task 11 的英文三段论探究这个问题。[实验 notebook](lab_syllogism.ipynb) · [English guide](readme_en.md)

## 运行准备

在 Jupyter 或 VS Code 中从本目录打开 notebook，选择第 12 周的 `cogsci` 内核。如缺少依赖，在该环境中安装 `pandas`、`matplotlib` 和 `ipykernel`。

默认模型为 `deepseek-flash`。在第 3 节的隐藏输入框中输入密钥，或在启动 Jupyter 或 VS Code 前设置 `LAB_API_KEY`。如使用其他兼容 Chat Completions 的服务，设置 `LAB_BASE_URL` 和 `LAB_MODEL`。

## 实验步骤

1. 判断两道例题的论证是否有效、结论是否可信。查看 [16 道训练样题](train_subtask1_sampled.csv)，预测模型在哪些条件下最容易出错。
2. 补全 `ask_validity()` 的请求体，关闭模型的思考模式。
3. 补全对 `ask_validity()` 的调用。设置 `RUN_LLM = True`，让模型在独立对话中逐题回答 `VALID` 或 `INVALID`。逐题结果保存在 `outputs/`。
4. 手动统计四种条件的答题结果，绘制各条件的正确率，计算总体正确率（ACC）、总内容效应（TCE）和综合分（CS）。
5. 用相同的模型和提示词跑完 [191 道测试题](test_subtask_1.json)，报告 ACC、TCE 和 CS。
