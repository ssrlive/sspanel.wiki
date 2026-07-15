## 在面板上创建节点

登入 面板后， 点击 `站点管理` -> `管理` -> `节点` 进入节点管理页面，创建 OverTLS 类型节点, 创建完成后点击`编辑`按钮打开新创建的节点，我们可以看到下图。

注意标注红色数字的几个地方，下面用得到。

<img width="860" height="1014" alt="image" src="https://github.com/user-attachments/assets/e17261d8-6bca-4b2e-a382-d4e95a8fdfb8" />

## 在节点 VPS 上安装 overtls 节点服务端

- 登入节点 VPS, 下载 overtls 节点脚本，并执行下列命令就开始安装了。
  ```bash
  curl -L https://github.com/ShadowsocksR-Live/overtls/raw/refs/heads/master/install/overtls-install-2026.sh -o overtls-install-2026.sh
  bash ./overtls-install-2026.sh install --use-sspanel yes
  ```
- 脚本一番操作后，要求你输入 6 个重要参数， 如下图的 红色数字。
  - 第1个是 节点的 域名，如果你确实为本节点主机准备了域名且DNS服务器也把该域名解析到了本主机，就使用域名；否则就直接敲回车跳过，直接使用本机的公网IP。
  - 第2个是 overtls 服务端的监听端口，脚本根据空闲端口随意挑了一个；如果你不想使用这个端口，可以输入你指定的端口数字。它是给客户端使用的。
  - 第3个是 随机生成的字符串，用于代表你节点的特殊路径，服务端判定以这个路径传入的请求为合法的 overtls 客户端请求，否则就判定为不相干的接入甚至是GFW探针流量。
    你可以使用这个随机的默认的字符串，也可以输入你自己指定的。
  - 第4,5,6就是面板相关的设置了，三个都很重要，不能出错。参考上面第一图的讯息用红色数字 4,5,6 的指示，分别填正确 节点ID, 面板服务器地址（可能包含端口号），节点与面板通讯的token字符串。
  - 六个参数都准备齐全后，回车等待安装完成。

<img width="860" height="600" alt="image" src="https://github.com/user-attachments/assets/dd12ef92-6c39-4c00-8eb6-7872de158251" />

- 安装完成后，脚本把最后的完整配置文件打印在屏幕上，如下图。

<img width="860" height="800" alt="image" src="https://github.com/user-attachments/assets/b400bff4-2c0a-46f5-b5bf-8b6d288959f9" />

- 把两个分隔线之间的数据，即红字 7 指示的部分，复制到剪贴板。然后把它覆盖粘贴到第一图所示的红字 7 的那个自定义配置编辑框。
- 把节点服务端的 域名 或 IP， 也就是第二图的 红字 1 指代那个域名或地址，填写到 第一图 的 红字 1 指示的 `连接地址` 上。
  >
  > 这里必须注意，如果你的 节点服务器 有域名，就填域名，没有域名，才填 IP, 如果你的这个节点是双栈的，那最好关掉 IPv6 协议栈。
  > 否则可能对接失败。
  > 
  > 这里有个如何 禁用 IPv6 的 [帖子](https://github.com/ShadowsocksR-Live/overtls/wiki/%E7%A6%81%E7%94%A8-IPv6)
  >
- 点击 第一图 的 节点 编辑器 的 `保存` 按钮， 完成整个节点对接过程。

## 对接结果

如果一切顺利，在一两分钟后，从 `管理员` 模式， `返回用户中心` 的普通用户模式，点开 `使用` -> `节点` ，
看到如下图那样， 节点由红变绿，鼠标移动到上面还出现 二维码，那么就是成功了。

<img width="860" height="752" alt="image" src="https://github.com/user-attachments/assets/18878a0f-6d9c-4f0f-a07a-5d2d92a78f85" />
