# AI Notify Privacy Policy / 隐私政策

[English](#english) · [简体中文](#简体中文)

## English

### Data collection and forwarding

AI Notify collects activity from the AI coding tools and sources you enable. Depending on your capture settings, local session traces can contain tool activity and conversation content. The desktop Collector stores its settings and queues locally. Your forwarding settings determine whether it sends event metadata, a reply summary, or a full reply to the Relay you configure.

### Relay, paired devices and push notifications

Your Relay operator controls the server and its database. The Relay stores events and device information for delivery, subject to the operator's retention and payload limits. Enrolled Android and Wear OS clients can receive events from that Relay. If you enable phone forwarding, the phone shares notification previews and requested replies with the paired watch. With system pairing, this uses the [Google Play services Wear OS Data Layer](https://developer.android.com/training/wearables/data/overview#options), which can route encrypted traffic through Google servers.

If the Relay operator configures Firebase Cloud Messaging, the Relay uses the device's registration token to address a push request. The request's application payload contains an event ID. The client retrieves the event content from the Relay.

### Your choices and data retention

You can adjust or disable capture and text forwarding, disconnect devices or unpair your watch, and clear local app data. Relay operators can revoke enrolled device credentials and configure server retention and deletion. Server backups may retain copies for as long as the operator keeps them. Contact your Relay operator about data on that server.

See the [Collector setup](https://github.com/JerrySkywalker/ai-notify-agent/blob/main/docs/collector-setup.md), [Relay administration](https://github.com/JerrySkywalker/ai-notify-relay/blob/main/docs/relay-setup.md), and [Android and Wear OS setup](https://github.com/JerrySkywalker/ai-notify-android/blob/main/docs/local-build.md) for configuration details.

## 简体中文

### 数据采集与转发

AI Notify 采集你已启用的 AI 编程工具和来源的活动。根据采集设置，本机会话轨迹可能包含工具活动和对话内容。桌面 Collector 在本机保存设置与队列。投递设置决定它向你配置的 Relay 发送事件元数据、回复摘要，还是完整回复。

### Relay、配对设备和推送通知

Relay 运营者管理服务器和数据库。Relay 保存投递所需的事件和设备信息，并按运营者设置的留存与容量限制处理。已入网的 Android 和 Wear OS 客户端可以从该 Relay 收取事件。启用手机转发后，手机会向配对手表转发通知预览和手表请求的回复。使用系统配对时，转发通过 [Google Play 服务的 Wear OS Data Layer](https://developer.android.com/training/wearables/data/overview#options)，加密流量可能经由 Google 服务器中转。

如果 Relay 运营者配置了 Firebase Cloud Messaging，Relay 会使用设备注册令牌指定推送目标。推送请求的应用数据包含事件 ID，客户端从 Relay 获取事件内容。

### 用户选择与数据留存

你可以调整或关闭采集和正文转发、断开设备连接或解除手表配对，也可以清除本地应用数据。Relay 运营者可撤销已入网设备的凭据，并配置服务器上的留存与删除规则。只要运营者仍保留服务器备份，备份中就可能留有副本。有关服务器上保存的数据，请联系该 Relay 的运营者。

配置细节见 [Collector 配置](https://github.com/JerrySkywalker/ai-notify-agent/blob/main/docs/collector-setup.md)、[Relay 管理](https://github.com/JerrySkywalker/ai-notify-relay/blob/main/docs/relay-setup.md)和 [Android 与 Wear OS 设置](https://github.com/JerrySkywalker/ai-notify-android/blob/main/docs/local-build.md)。
