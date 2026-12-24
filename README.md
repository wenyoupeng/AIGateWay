# AIGateWay

独立部署的 LLM 网关控制面：new-api 统一鉴权/计量/用量面板，magpie 作为订阅桥上游渠道。

## 架构分层

```
消费方(DevPilot / 局域网主力机 Agent / 任何 OpenAI 兼容客户端)
    │  OpenAI 兼容协议 + 独立 key 鉴权
    ▼
new-api (llm-gateway)        ← 控制面:鉴权 / 计量 / 路由 / 用量面板
    │  渠道直连
    ├─▶ magpie:3425          ← 数据面适配器:Devin/Codex 订阅桥
    │       └─ 境外上游经 squid→sing-box→VPS 单点上联链
    └─▶ deepseek / zhipu     ← 国产模型 API 国内直连
```

**控制面/数据面分离**：鉴权计量路由在 new-api，订阅协议桥接在 magpie，
每层可独立替换（明天 magpie 换成官方 API key，消费方零感知）。

## 部署

```bash
# 服务器上一次性操作
sudo mkdir -p /opt/llm-gateway/data
cd /opt/llm-gateway
# 放入 deploy/llm-gateway/ 下的 docker-compose.yml,cp .env.example .env 并修改
sudo docker compose up -d
```

首次启动后面板 `http://<主机>:3000`,默认账号 `root` / `123456`,**立即改密**。

## 运维

```bash
# 启停
cd /opt/llm-gateway && sudo docker compose up -d / down / restart

# 日志
sudo docker logs llm-gateway --tail 50

# 回滚(配置错误时)
sudo cp docker-compose.yml.bak docker-compose.yml && sudo docker compose up -d
```

## 安全边界

- 3000 端口监听 0.0.0.0（有意设计）：鉴权由 key 承担，不依赖网络位置
- 密钥/渠道 key 只存在于服务器 `.env` 与 sqlite 中，**严禁入库**
- 公网暴露需经 frpc 映射域名时再评估——面板本身不建议公网开放
