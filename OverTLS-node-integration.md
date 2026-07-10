## 在面板上创建节点

登入 面板后， 点击 `站点管理` -> `管理` -> `节点` 进入节点管理页面，创建节点, 完成后点击`编辑`按钮打开新创建的节点，我们可以看到下图。

注意标注红色数字的几个地方，下面用得到。

<img width="860" height="1014" alt="image" src="https://github.com/user-attachments/assets/e17261d8-6bca-4b2e-a382-d4e95a8fdfb8" />

## 在节点 VPS 上开始安装 overtls 节点服务端

- 登入节点 VPS, 下载 overtls 节点脚本，并执行下列命令就开始安装了。
  ```bash
  curl -L https://github.com/ShadowsocksR-Live/overtls/raw/refs/heads/master/install/overtls-install-2026.sh -o overtls-install-2026.sh
  bash ./overtls-install-2026.sh install --use-sspanel yes
  ```

<img width="860" height="600" alt="image" src="https://github.com/user-attachments/assets/dd12ef92-6c39-4c00-8eb6-7872de158251" />

<img width="860" height="800" alt="image" src="https://github.com/user-attachments/assets/b400bff4-2c0a-46f5-b5bf-8b6d288959f9" />
