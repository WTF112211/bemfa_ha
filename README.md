
1. 在 HACS 的右上角菜单中选择 **自定义存储库**
2. 填写存储库地址：`https://github.com/bemfa/bemfa_cloud_ha`
3. 类型选择 **集成**
4. 添加后搜索 **Bemfa Cloud** 并下载
5. 重启 Home Assistant

### 手动安装

1. 打开 Home Assistant 配置目录，也就是包含 `configuration.yaml` 的目录
2. 如果没有 `custom_components` 目录，请创建一个
3. 将本仓库的 `custom_components/bemfa_cloud` 复制到 HA 的 `custom_components` 目录中
4. 重启 Home Assistant

## 配置说明

由https://github.com/bemfa/bemfa_cloud_ha 项目修改而来
