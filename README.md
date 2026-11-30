# NKU_CS-SE_grade1

南开大学信科大类大一学习资料，包含课程复习资料，期末真题，学习经验等等

## 目录

| 课程 | 内容 |
| --- | --- |
| 高数AⅠ | 期末真题、练习题、参考书、大学生数学竞赛资料 |
| 线性代数 | 真题、满绩笔记、教材 |
| 习概 | 期末复习资料、课后题答案、回忆版真题 |
| 体育理论考试 | 题库与课程资料 |
| 英语口语与写作 | 作文汇总 |

## 如何下载

本仓库是 **公开（public）** 仓库，任何人无需登录、无需申请权限即可下载全部内容。如果下载失败，基本都是网络原因，不是权限问题。

**方式一：网页直接下载 ZIP**

仓库页面右上角绿色 `Code` 按钮 → `Download ZIP`（整个仓库约 300 MB）。

**方式二：HTTPS 克隆（推荐）**

```bash
git clone https://github.com/ToniKroos8CR7/NKU_CS-SE_grade1.git
```

请务必使用 `https://` 开头的地址。`git@github.com:...` 这类 SSH 地址在本机 22 端口被网络阻断时会直接超时，这与仓库权限无关。

**SSH 22 端口不通时（改用 SSH over 443）**

GitHub 官方支持通过 443 端口走 SSH。在 `~/.ssh/config` 中加入：

```
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

然后仍用 `git@github.com:...` 的地址即可。

**只想下载某一门课（仓库较大，可省流量）**

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/ToniKroos8CR7/NKU_CS-SE_grade1.git
cd NKU_CS-SE_grade1
git sparse-checkout set 高数AⅠ
```

把最后的 `高数AⅠ` 换成需要的课程目录名即可。

## 说明

- 仓库中有少量 50 MB 以上的 PDF，首次克隆会慢一些，属正常现象。
- `高数AⅠ/` 下的《考研题库答案》约 152 MB，超过 GitHub 单文件 100 MB 上限，暂未收录。
