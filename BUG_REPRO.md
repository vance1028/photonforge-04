# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一个还没有产出任何光学读数的校准批次被取消后，批次显示 cancelled，但里面的测量任务仍停在 in_progress，测试台无法重新排程。请修复取消操作，使符合条件的任务与批次在同一事务中恢复到可重新安排的状态，版本冲突时则全部不变。现有测试保持不变，也不能跳过验证或削弱断言。

## 含 Bug 版本

- 仓库：vance1028/photonforge-04
- 仓库地址：https://github.com/vance1028/photonforge-04.git
- parent SHA：629da6606d21869638632517e22933b3c1639ba0

## 复现步骤

```bash
git clone -- https://github.com/vance1028/photonforge-04.git bug-repro
cd bug-repro
git checkout --detach 629da6606d21869638632517e22933b3c1639ba0
go test ./internal/integration -run ^TestHTTPWorkflowCoversPublicBackendRoutes$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestHTTPWorkflowCoversPublicBackendRoutes$ -count=1 -v
=== RUN   TestHTTPWorkflowCoversPublicBackendRoutes
    http_workflow_test.go:152: cancelled case_recordBatch left task status=in_progress
--- FAIL: TestHTTPWorkflowCoversPublicBackendRoutes (0.62s)
FAIL
FAIL	photonforge-calibration/internal/integration	0.619s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestHTTPWorkflowCoversPublicBackendRoutes$ -count=1 -v
=== RUN   TestHTTPWorkflowCoversPublicBackendRoutes
    http_workflow_test.go:152: cancelled case_recordBatch left task status=in_progress
--- FAIL: TestHTTPWorkflowCoversPublicBackendRoutes (0.53s)
FAIL
FAIL	photonforge-calibration/internal/integration	0.690s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

一个还没有产出任何光学读数的校准批次被取消后，批次显示 cancelled，但里面的测量任务仍停在 in_progress，测试台无法重新排程；取消操作，使符合条件的任务与批次在同一事务中恢复到可重新安排的状态，版本冲突时则全部不变。固定 main 上的 TestHTTPWorkflowCoversPublicBackendRoutes 应稳定暴露这项业务偏差；被测模型修改后，独立 post_fix 会话执行同一条验证命令必须通过，./internal/integration 中原有合法路径也保持正常。测试文件和该用例的断言不作迁就。
