# 已安装git，vscode报下载适合的git
* 扩展中添加GitLens — Git supercharged
* ![image](https://user-images.githubusercontent.com/112628282/188292333-e2374d98-f31e-4238-8323-dd7257706c68.png)
* 环境变量中-用户变量配置-git相关
* ![image](https://user-images.githubusercontent.com/112628282/188292212-a2e04156-5013-4f1b-ad12-11cbd35bfc21.png)
* ![image](https://user-images.githubusercontent.com/112628282/188292219-6dab51a4-8d2e-4537-a65b-3b2f0a308b2d.png)
# git配置vscode为git的默认编辑器
* 确保你已经安装了VsCode并且配置了环境变量
* ![image](https://user-images.githubusercontent.com/112628282/188292249-f27b4e5f-92e2-49ee-9a7a-b8a418ad1c6f.png)
* ![image](https://user-images.githubusercontent.com/112628282/188292255-2f9aca2f-8f1e-4a9d-9e29-f88e8c00b073.png)
* 配置core.editor属性：git config --global core.editor "code --wait --new-window"
* 想恢复Vim：git config --global --unset core.editor
