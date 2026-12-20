# EdwardWoodhub 公共 CI/CD 模板仓库

本仓库用于集中维护跨仓库复用的 GitHub Actions 工作流。

## 1. 同步 GHCR 镜像至阿里云 ACR（含历史版本打标）

工作流路径：`EdwardWoodhub/.github/.github/workflows/sync-ghcr-to-acr.yml@main`

### 打标规则
- `schedule` 定时构建：`nightly-YYYYMMDD-HHMMSS`
- `workflow_dispatch` 手动构建：`manual-YYYYMMDD-HHMMSS-<short_sha>`
- `push` 提交构建：`commit-YYYYMMDD-HHMMSS-<short_sha>`
- 同时推送不可变历史标签与 `latest` 标签。

### 前置条件（在调用仓库的 Secrets 中配置）
- `ALIYUN_ACR_REGISTRY`
- `ALIYUN_ACR_NAMESPACE`
- `ALIYUN_ACR_USERNAME`
- `ALIYUN_ACR_PASSWORD`

### 极简调用示例（默认镜像名与仓库名一致）
~~~yaml
  sync-to-acr:
    needs: build
    if: (github.event_name == 'push' && github.ref == 'refs/heads/main') || github.event_name == 'workflow_dispatch' || github.event_name == 'schedule'
    uses: EdwardWoodhub/.github/.github/workflows/sync-ghcr-to-acr.yml@main
    secrets: inherit
~~~

### 进阶调用示例（自定义镜像名 / 指定精确源标签）
~~~yaml
  sync-to-acr:
    needs: build
    if: (github.event_name == 'push' && github.ref == 'refs/heads/main') || github.event_name == 'workflow_dispatch' || github.event_name == 'schedule'
    uses: EdwardWoodhub/.github/.github/workflows/sync-ghcr-to-acr.yml@main
    with:
      oci_image_name: custom-image-name
      source_tag: ${{ needs.build.outputs.release_tag || 'latest' }}
      target_tag: ${{ needs.build.outputs.release_tag || '' }}
    secrets: inherit
~~~
