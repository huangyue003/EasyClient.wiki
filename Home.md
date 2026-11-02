# EasyClient Wiki

EasyClient 是面向仪器和上位机的 .NET 10 通信库，统一提供 TCP、UDP 和串口的发送、请求响应及主动数据回调。

## 文档入口

- [项目结构与使用指南](https://github.com/huangyue003/EasyClient/blob/main/PROJECT-GUIDE.md)：架构、URI 配置、使用示例、错误处理及扩展方式。
- [测试覆盖率评估](https://github.com/huangyue003/EasyClient/blob/main/TEST-COVERAGE.md)：覆盖率数据、已验证场景与后续测试建议。
- [源代码仓库](https://github.com/huangyue003/EasyClient)

## 核心功能

- TCP 后台连接、断线重连和分块发送。
- UDP 本地端点绑定、远端来源过滤和空数据报接收。
- 串口参数配置、异步收发及写超时处理。
- 请求响应串行调度，支持总超时和取消。
- 顺序执行主动数据回调，并限制队列容量。
- 通过 `await using` 异步释放资源。

## 项目结构

| 组件 | 职责 |
|---|---|
| `EasyClient` | 推荐业务入口，管理通道重置与关闭 |
| `ChannelBase` | 调度、响应累计、超时及回调队列 |
| `TcpClientChannel` | TCP 连接、接收与重连 |
| `UdpChannel` | UDP 收发、端点与来源过滤 |
| `SerialIOChannel` | 串口打开、收发与关闭 |
| `ChannelCreator` | URI 校验和通道创建 |
| `SerialWriteOperation` | 协调串口写入和取消时序 |

## 快速开始

需要 **.NET 10 SDK**。

```powershell
git clone https://github.com/huangyue003/EasyClient.git
cd EasyClient

dotnet restore IFactory.Interaction.EasyClient.slnx
dotnet build IFactory.Interaction.EasyClient.slnx -c Release
dotnet test IFactory.Interaction.EasyClient.slnx -c Release --filter 'Category!=SerialIntegration'
```

在业务项目中添加项目引用：

```powershell
dotnet add <你的项目.csproj> reference IFactory.Interaction.EasyClient/IFactory.Interaction.EasyClient.csproj
```

## TCP 使用示例

TCP 构造后会在后台连接，发送前需要等待连接建立。

```csharp
using IFactory.Interaction.EasyClient;

await using var client = new EasyClient("tcp://127.0.0.1:9000");

using var cancellation =
    new CancellationTokenSource(TimeSpan.FromSeconds(5));

while (!client.Channel.IsConnected)
    await Task.Delay(20, cancellation.Token);

ReadOnlyMemory<byte> command = new byte[] { 0x01, 0x02 };

List<byte> response = await client.SendReceiveAsync(
    command,
    millisecondsTimeout: 2000,
    expectReceiveLength: 4,
    cancellationToken: cancellation.Token);

Console.WriteLine(Convert.ToHexString(response.ToArray()));
```

命令和响应长度仅作示例，请替换为实际设备协议。

## URI 配置

| 通道 | 示例 |
|---|---|
| TCP | `tcp://127.0.0.1:9000/?ReceiceBuffer=6144` |
| UDP | `udp://127.0.0.1:0/?RemoteEndPoint=127.0.0.1:9001` |
| 串口 | `sio://COM1/?BaudRate=115200&DataBits=8&Parity=None&StopBits=One` |

端点使用字面 IP，不解析域名。参数名不区分大小写；`ReceiceBuffer` 保留历史拼写。

## 使用注意事项

- 预期响应长度按**字节**计算。
- `expectReceiveLength = 0` 表示第一次收到的数据块就完成请求，不保证是一整帧。
- 总超时覆盖排队、发送和响应等待。
- TCP、串口都是字节流；CRC、帧边界、报文 ID 和迟到响应关联由上层协议处理。
- 主动回调应尽快返回，避免阻塞后续数据处理。
- `CloseAsync()` 永久关闭当前客户端；关闭后需新建实例。
- UI 线程优先使用异步接口。

## 测试与覆盖率

截至 2026-11-02，本机 Release 验证结果：

| 测试模式 | 通过数 | 行覆盖率 | 分支覆盖率 |
|---|---:|---:|---:|
| 完整测试，包含 VSPD | 68 | 90.96% | 84.16% |
| 非串口测试，适用于 CI | 62 | 79.56% | 80.40% |

串口测试需提前创建相连的 **COM1 ↔ COM2** 虚拟串口，并确保端口空闲：

```powershell
$env:EASYCLIENT_SERIAL_TESTS = '1'
dotnet test IFactory.Interaction.EasyClient.slnx -c Release
```

VSPD 测试不能替代所有真实串口驱动的故障验证。详细测试边界见覆盖率评估文档。