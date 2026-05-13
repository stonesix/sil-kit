# SIL Kit 项目Code Wiki

## 目录

1. [项目概述](#1-项目概述)
2. [项目架构](#2-项目架构)
3. [核心模块详解](#3-核心模块详解)
4. [主要类与函数说明](#4-主要类与函数说明)
5. [依赖关系](#5-依赖关系)
6. [项目运行方式](#6-项目运行方式)
7. [示例代码](#7-示例代码)
8. [构建与测试](#8-构建与测试)

---

## 1. 项目概述

### 1.1 项目简介

**SIL Kit (Software-in-the-Loop Kit)** 是一个开源的C++库，用于连接软件在环(SIL)仿真环境。该项目由Vector Informatik GmbH开发和维护。

**项目特点**:
- 支持多种车载通信协议：CAN、CAN FD、CAN XL、Ethernet、FlexRay、LIN
- 提供PubSub和RPC等数据通信服务
- 支持分布式仿真和实时时间同步
- 提供网络仿真器接口，可模拟真实的车辆网络
- 支持消息追踪和回放功能
- 跨平台支持：Windows、Linux、macOS

**主要目标**:
- 简化不同仿真工具之间的集成
- 提供统一的通信抽象层
- 支持虚拟ECU和真实ECU的混合仿真

### 1.2 项目结构

```
/workspace/
├── SilKit/                      # 主库代码
│   ├── include/                 # 公共头文件
│   │   └── silkit/              # C++ API头文件
│   │       ├── capi/            # C API头文件
│   │       ├── config/          # 配置相关
│   │       ├── participant/      # 参与者接口
│   │       ├── services/        # 服务层
│   │       └── util/            # 工具类
│   ├── source/                  # 实现代码
│   │   ├── capi/                # C API实现
│   │   ├── config/              # 配置实现
│   │   ├── core/                # 核心通信层
│   │   ├── dashboard/           # Dashboard客户端
│   │   ├── extensions/          # 扩展机制
│   │   ├── services/            # 服务实现
│   │   ├── tracing/             # 追踪功能
│   │   ├── util/                # 工具实现
│   │   └── wire/                # 线格式消息
│   └── IntegrationTests/        # 集成测试
├── Demos/                       # 演示程序
│   ├── api/                     # API演示
│   ├── communication/            # 通信协议演示
│   └── configs/                 # 配置文件
├── Utilities/                   # 实用工具
│   ├── SilKitRegistry/          # 注册表服务
│   ├── SilKitSystemController/  # 系统控制器
│   └── SilKitMonitor/           # 监控工具
└── ThirdParty/                  # 第三方依赖
```

---

## 2. 项目架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户应用层                                 │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │CAN/CANFD│ │Ethernet │ │Flexray  │ │   LIN   │ │PubSub   │  │
│  │  /CANXL  │ │         │ │         │ │         │ │  /RPC   │  │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘  │
└───────┼───────────┼───────────┼───────────┼───────────┼────────┘
        │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼
┌─────────────────────────────────────────────────────────────────┐
│                        服务层 (Services)                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  CanController | EthernetController | FlexrayController  │   │
│  │  LinController | DataPublisher/Subscriber | RpcServer   │   │
│  │                | LifecycleService | SystemMonitor         │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     核心通信层 (Core/VAsio)                       │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐           │
│  │ VAsioRegistry│ │VAsioConnection│ │MessageSerdes │           │
│  └──────────────┘ └──────────────┘ └──────────────┘           │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      网络传输层                                   │
│     TCP/IP sockets  |  Unix Domain Sockets  |  ASIO            │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 层级说明

| 层级 | 描述 | 主要组件 |
|------|------|----------|
| **用户应用层** | 用户编写的仿真代码 | 控制器、服务创建、消息处理 |
| **服务层** | 业务逻辑封装 | 各类Controller、Lifecycle、SystemMonitor |
| **核心通信层** | 消息路由和序列化 | VAsioConnection、Registry、消息编解码 |
| **网络传输层** | 底层通信 | TCP/UDP Socket、Domain Socket、ASIO |

---

## 3. 核心模块详解

### 3.1 参与者模块 (Participant)

**位置**: `SilKit/source/core/participant/`

**核心类**:
- `Participant`: 主参与者类，管理所有控制器和服务
- `CreateParticipant()`: 工厂函数，创建参与者实例

**职责**:
- 初始化仿真环境
- 管理控制器生命周期
- 处理配置解析

### 3.2 通信中间件模块 (VAsio)

**位置**: `SilKit/source/core/vasio/`

**核心组件**:

| 组件 | 描述 |
|------|------|
| `VAsioRegistry` | 服务注册中心，管理所有参与者连接 |
| `VAsioConnection` | 参与者连接管理，处理消息收发 |
| `VAsioPeer` | 对等连接抽象，表示与其他参与者的连接 |
| `SilKitLink` | 虚拟链路，管理网络上的消息路由 |

**关键特性**:
- 支持TCP和Unix Domain Socket
- 自动服务发现
- 消息订阅/发布机制
- 协议版本协商

### 3.3 服务发现模块 (ServiceDiscovery)

**位置**: `SilKit/source/core/service/`

**核心类**:
- `IServiceDiscovery`: 服务发现接口
- `ServiceDiscovery`: 服务发现实现
- `ServiceDescriptor`: 服务描述符

**职责**:
- 注册和发现仿真网络中的服务
- 维护服务目录
- 处理服务上下线事件

### 3.4 业务流程模块 (Orchestration)

**位置**: `SilKit/source/services/orchestration/`

**核心组件**:

| 组件 | 描述 |
|------|------|
| `LifecycleService` | 管理参与者的生命周期状态 |
| `TimeSyncService` | 仿真时间同步服务 |
| `SystemMonitor` | 监控系统状态 |
| `SystemController` | 系统控制器 |

**参与者状态机**:
```
Invalid → ServicesCreated → CommunicationInitializing 
        → CommunicationInitialized → ReadyToRun 
        → Running ↔ Paused → Stopping → Stopped 
        → ShuttingDown → Shutdown
        ↓
       Error → Aborting
```

### 3.5 总线控制器服务

**位置**: `SilKit/source/services/can/`、`ethernet/`、`flexray/`、`lin/`

#### 3.5.1 CAN Controller

**核心功能**:
- `CreateCanController()`: 创建CAN控制器
- `SendFrame()`: 发送CAN帧
- `Start()`/`Stop()`/`Reset()`: 控制器状态管理
- `AddFrameHandler()`: 注册帧接收回调

**数据结构**:
```cpp
struct CanFrame {
    uint32_t id;           // CAN标识符
    CanFrameFlag flags;    // 帧标志(IDE/RTR/FD/BRS/ESI/XLF/SEC)
    uint16_t dlc;          // 数据长度码
    uint8_t sdt;           // SDU类型
    uint8_t vcid;          // 虚拟CAN网络ID
    uint32_t af;           // 验收字段
    ByteVector data;       // 数据载荷
};
```

#### 3.5.2 Ethernet Controller

**核心功能**:
- `CreateEthernetController()`: 创建以太网控制器
- `SendFrame()`: 发送以太网帧
- `Start()`/`Stop()`: 控制器状态管理

#### 3.5.3 FlexRay Controller

**核心功能**:
- 集群参数配置
- 节点参数配置
- 发送缓冲区管理
- 符号/帧事件处理

#### 3.5.4 LIN Controller

**核心功能**:
- `SendFrame()`: 发送LIN帧
- `SendFrameHeader()`: 发送帧头
- `Wakeup()`: 唤醒LIN总线

### 3.6 数据通信服务

#### 3.6.1 PubSub (发布/订阅)

**位置**: `SilKit/source/services/pubsub/`

**核心组件**:
- `DataPublisher`: 数据发布者
- `DataSubscriber`: 数据订阅者
- `PubSubSpec`: 发布/订阅规格

**关键方法**:
```cpp
// 创建发布者
IDataPublisher* CreateDataPublisher(
    const std::string& canonicalName,
    const PubSubSpec& dataSpec,
    size_t history = 0);

// 发布数据
void Publish(const ByteVector& data);

// 创建订阅者
IDataSubscriber* CreateDataSubscriber(
    const std::string& canonicalName,
    const PubSubSpec& dataSpec,
    DataMessageHandler handler);
```

#### 3.6.2 RPC (远程过程调用)

**位置**: `SilKit/source/services/rpc/`

**核心组件**:
- `RpcServer`: RPC服务器
- `RpcClient`: RPC客户端
- `RpcCallHandle`: 调用句柄

**关键方法**:
```cpp
// 服务器提交结果
void SubmitResult(RpcCallHandle* callHandle, const ByteVector& returnData);

// 客户端发起调用
void Call(const ByteVector& argumentData, void* userContext);

// 带超时的调用
void CallWithTimeout(const ByteVector& argumentData, 
                     NanosecondsTime timeout, 
                     void* userContext);
```

### 3.7 配置模块

**位置**: `SilKit/source/config/`

**核心类**:
- `ParticipantConfiguration`: 参与者配置
- `YamlParser`: YAML解析器
- `YamlValidator`: 配置验证器

**配置结构**:
```yaml
# 示例配置
schemaVersion: "1"
participantName: "MyParticipant"

canControllers:
  - name: "CanController1"
    network: "CAN1"

ethernetControllers:
  - name: "EthController1"
    network: "Ethernet1"

middleware:
  registryUri: "silkit://localhost:8500"
  enableDomainSockets: true

logging:
  level: "Info"
```

### 3.8 C API层

**位置**: `SilKit/include/silkit/capi/` 和 `SilKit/source/capi/`

**主要C API**:

| API | 描述 |
|-----|------|
| `SilKit_Participant_Create()` | 创建参与者 |
| `SilKit_CanController_Create()` | 创建CAN控制器 |
| `SilKit_DataPublisher_Create()` | 创建数据发布者 |
| `SilKit_LifecycleService_Create()` | 创建生命周期服务 |
| `SilKit_TimeSyncService_Create()` | 创建时间同步服务 |

**使用示例**:
```c
SilKit_Participant* participant;
SilKit_ParticipantConfiguration* config;
SilKit_CanController* canCtrl;

// 创建参与者
SilKit_Participant_Create(&participant, config, "MyParticipant", 
                          "silkit://localhost:8500");

// 创建CAN控制器
SilKit_CanController_Create(&canCtrl, participant, "Can1", "CAN1");

// 启动控制器
SilKit_CanController_Start(canCtrl);
```

---

## 4. 主要类与函数说明

### 4.1 参与者创建

```cpp
// 头文件: silkit/SilKit.hpp
namespace SilKit {

// 创建参与者（自动选择注册表）
auto CreateParticipant(
    std::shared_ptr<Config::IParticipantConfiguration> participantConfig,
    const std::string& participantName) -> std::unique_ptr<IParticipant>;

// 创建参与者（指定注册表URI）
auto CreateParticipant(
    std::shared_ptr<Config::IParticipantConfiguration> participantConfig,
    const std::string& participantName,
    const std::string& registryUri) -> std::unique_ptr<IParticipant>;

}
```

### 4.2 IParticipant 接口

```cpp
// 头文件: silkit/participant/IParticipant.hpp
class IParticipant {
public:
    virtual ~IParticipant() = default;
    
    // 控制器创建
    virtual auto CreateCanController(const std::string& canonicalName,
                                     const std::string& networkName) 
        -> Services::Can::ICanController* = 0;
    
    virtual auto CreateEthernetController(const std::string& canonicalName,
                                          const std::string& networkName)
        -> Services::Ethernet::IEthernetController* = 0;
    
    virtual auto CreateFlexrayController(const std::string& canonicalName,
                                          const std::string& networkName)
        -> Services::Flexray::IFlexrayController* = 0;
    
    virtual auto CreateLinController(const std::string& canonicalName,
                                     const std::string& networkName)
        -> Services::Lin::ILinController* = 0;
    
    // 数据通信
    virtual auto CreateDataPublisher(const std::string& canonicalName,
                                     const PubSubSpec& dataSpec,
                                     size_t history = 0)
        -> Services::PubSub::IDataPublisher* = 0;
    
    virtual auto CreateDataSubscriber(const std::string& canonicalName,
                                      const PubSubSpec& dataSpec,
                                      DataMessageHandler handler)
        -> Services::PubSub::IDataSubscriber* = 0;
    
    // RPC
    virtual auto CreateRpcClient(const std::string& canonicalName,
                                const RpcSpec& dataSpec,
                                RpcCallResultHandler handler)
        -> Services::Rpc::IRpcClient* = 0;
    
    virtual auto CreateRpcServer(const std::string& canonicalName,
                                const RpcSpec& dataSpec,
                                RpcCallHandler handler)
        -> Services::Rpc::IRpcServer* = 0;
    
    // 生命周期
    virtual auto CreateLifecycleService(LifecycleConfiguration config)
        -> Services::Orchestration::ILifecycleService* = 0;
    
    virtual auto CreateSystemMonitor()
        -> Services::Orchestration::ISystemMonitor* = 0;
    
    // 日志
    virtual auto GetLogger() -> Services::Logging::ILogger* = 0;
};
```

### 4.3 CAN Controller 接口

```cpp
// 头文件: silkit/services/can/ICanController.hpp
class ICanController {
public:
    virtual ~ICanController() = default;
    
    // 状态管理
    virtual void Start() = 0;
    virtual void Stop() = 0;
    virtual void Sleep() = 0;
    virtual void Reset() = 0;
    virtual auto GetState() -> CanControllerState = 0;
    
    // 发送
    virtual void SendFrame(const CanFrame& frame, void* userContext = nullptr) = 0;
    virtual void SetBaudRate(uint32_t rate, uint32_t fdRate = 0, 
                            uint32_t xlRate = 0) = 0;
    
    // 回调处理
    virtual auto AddFrameHandler(FrameHandler handler, DirectionMask directionMask)
        -> HandlerId = 0;
    virtual void RemoveFrameHandler(HandlerId handlerId) = 0;
    
    virtual auto AddFrameTransmitHandler(FrameTransmitHandler handler,
                                         CanTransmitStatusMask statusMask)
        -> HandlerId = 0;
    virtual void RemoveFrameTransmitHandler(HandlerId handlerId) = 0;
    
    virtual auto AddStateChangeHandler(StateChangeHandler handler)
        -> HandlerId = 0;
    virtual void RemoveStateChangeHandler(HandlerId handlerId) = 0;
    
    virtual auto AddErrorStateChangeHandler(ErrorStateChangeHandler handler)
        -> HandlerId = 0;
    virtual void RemoveErrorStateChangeHandler(HandlerId handlerId) = 0;
};
```

### 4.4 Lifecycle Service 接口

```cpp
// 头文件: silkit/services/orchestration/ILifecycleService.hpp
class ILifecycleService {
public:
    virtual ~ILifecycleService() = default;
    
    // 状态查询
    virtual auto State() -> ParticipantState = 0;
    virtual auto Status() -> ParticipantStatus = 0;
    
    // 生命周期控制
    virtual void StartLifecycle() = 0;
    virtual void WaitForLifecycleToComplete() -> ParticipantState = 0;
    virtual void ReportError(const std::string& reason) = 0;
    virtual void Pause(const std::string& reason) = 0;
    virtual void Continue() = 0;
    virtual void Stop(const std::string& reason) = 0;
    
    // 回调设置
    virtual void SetCommunicationReadyHandler(CommunicationReadyHandler handler) = 0;
    virtual void SetCommunicationReadyHandlerAsync(CommunicationReadyHandler handler) = 0;
    virtual void CompleteCommunicationReadyHandlerAsync() = 0;
    virtual void SetStartingHandler(StartingHandler handler) = 0;
    virtual void SetStopHandler(StopHandler handler) = 0;
    virtual void SetShutdownHandler(ShutdownHandler handler) = 0;
    virtual void SetAbortHandler(AbortHandler handler) = 0;
};
```

### 4.5 Time Sync Service 接口

```cpp
// 头文件: silkit/services/orchestration/ITimeSyncService.hpp
class ITimeSyncService {
public:
    virtual ~ITimeSyncService() = default;
    
    virtual void SetSimulationStepHandler(SimulationStepHandler handler,
                                          NanosecondsTime initialStepSize) = 0;
    
    virtual void SetSimulationStepHandlerAsync(SimulationStepHandler handler,
                                               NanosecondsTime initialStepSize) = 0;
    
    virtual void CompleteSimulationStep() = 0;
    virtual void Now(NanosecondsTime& outNow) = 0;
};
```

### 4.6 配置相关

```cpp
// 头文件: silkit/config/IParticipantConfiguration.hpp
class IParticipantConfiguration {
public:
    virtual ~IParticipantConfiguration() = default;
    
    virtual auto CreateFromString(const std::string& configString,
                                  const std::string& configFormat)
        -> std::shared_ptr<IParticipantConfiguration> = 0;
    
    virtual auto CreateFromFile(const std::string& configFilePath)
        -> std::shared_ptr<IParticipantConfiguration> = 0;
    
    virtual auto ToYamlString() const -> std::string = 0;
    virtual auto ToJsonString() const -> std::string = 0;
};
```

---

## 5. 依赖关系

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| CMake | ≥ 3.13 | 构建系统 |
| C++17 | - | 编译器要求 |
| ASIO | bundled | 异步网络通信 |
| RapidYAML | 0.9.0 (bundled) | YAML配置解析 |

### 5.2 内部模块依赖图

```
                    ┌─────────────────┐
                    │  User Code      │
                    └────────┬────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│                    SilKit.hpp                           │
│  (CreateParticipant, IParticipant)                       │
└────────────────────────┬────────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐
    │Services: │   │Config:   │   │Orchestr: │
    │Can/Eth/  │   │Participa │   │Lifecycle │
    │Flex/LIN  │   │ntConfig  │   │TimeSync  │
    └────┬─────┘   └────┬─────┘   └────┬─────┘
         │              │              │
         └──────────────┼──────────────┘
                        ▼
         ┌──────────────────────────────┐
         │    Core: VAsioConnection     │
         │    (消息路由、连接管理)        │
         └──────────────┬───────────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │VAsioPeer │  │Registry  │  │Serdes    │
    │(对等连接)│  │(注册表)  │  │(序列化)  │
    └────┬─────┘  └────┬─────┘  └────┬─────┘
         │             │             │
         └─────────────┼─────────────┘
                       ▼
         ┌──────────────────────────┐
         │   Network: ASIO/TCP/UDP   │
         └──────────────────────────┘
```

### 5.3 消息类型注册

VAsioConnection中注册了所有SIL Kit消息类型：

```cpp
using SilKitMessageTypes = std::tuple<
    // 日志消息
    Services::Logging::LogMsg,
    
    // 业务流程消息
    Services::Orchestration::NextSimTask,
    Services::Orchestration::SystemCommand,
    Services::Orchestration::ParticipantStatus,
    Services::Orchestration::WorkflowConfiguration,
    
    // 数据PubSub消息
    Services::PubSub::WireDataMessageEvent,
    
    // RPC消息
    Services::Rpc::FunctionCall,
    Services::Rpc::FunctionCallResponse,
    
    // CAN消息
    Services::Can::WireCanFrameEvent,
    Services::Can::CanFrameTransmitEvent,
    Services::Can::CanControllerStatus,
    Services::Can::CanConfigureBaudrate,
    Services::Can::CanSetControllerMode,
    
    // Ethernet消息
    Services::Ethernet::WireEthernetFrameEvent,
    Services::Ethernet::EthernetFrameTransmitEvent,
    Services::Ethernet::EthernetStatus,
    Services::Ethernet::EthernetSetMode,
    
    // LIN消息
    Services::Lin::LinSendFrameRequest,
    Services::Lin::LinSendFrameHeaderRequest,
    Services::Lin::LinTransmission,
    Services::Lin::LinWakeupPulse,
    Services::Lin::WireLinControllerConfig,
    Services::Lin::LinControllerStatusUpdate,
    Services::Lin::LinFrameResponseUpdate,
    
    // FlexRay消息
    Services::Flexray::WireFlexrayFrameEvent,
    Services::Flexray::WireFlexrayFrameTransmitEvent,
    Services::Flexray::FlexraySymbolEvent,
    Services::Flexray::FlexraySymbolTransmitEvent,
    Services::Flexray::FlexrayCycleStartEvent,
    Services::Flexray::FlexrayHostCommand,
    Services::Flexray::FlexrayControllerConfig,
    Services::Flexray::FlexrayTxBufferConfigUpdate,
    Services::Flexray::WireFlexrayTxBufferUpdate,
    Services::Flexray::FlexrayPocStatusEvent,
    
    // 发现消息
    Core::Discovery::ParticipantDiscoveryEvent,
    Core::Discovery::ServiceDiscoveryEvent,
    
    // 请求/响应消息
    Core::RequestReply::RequestReplyCall,
    Core::RequestReply::RequestReplyCallReturn,
    
    // 指标消息
    VSilKit::MetricsUpdate
>;
```

---

## 6. 项目运行方式

### 6.1 运行时组件

SIL Kit仿真系统包含以下运行时组件：

```
┌─────────────────────────────────────────────────────┐
│                 SIL Kit Registry                     │
│  (sil-kit-registry)                                 │
│  - 监听端口: 默认 8500                              │
│  - 管理参与者连接                                     │
│  - 协调仿真启动                                      │
└───────────────────────┬─────────────────────────────┘
                        │
           ┌────────────┼────────────┐
           ▼            ▼            ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ Particpnt1│  │ Particpnt2│  │ Particpnt3│
    │          │  │          │  │          │
    │ CanCtrl   │  │ EthCtrl  │  │RpcServer │
    └──────────┘  └──────────┘  └──────────┘
```

### 6.2 启动流程

1. **启动Registry**:
```bash
sil-kit-registry --registry-configuration RegistryConfig.yaml
```

2. **启动参与者**:
```bash
./MySimulationParticipant --participant-configuration SimConfig.yaml
```

3. **参与者连接流程**:
```
Participant                  Registry                    Other Participants
    │                           │                               │
    │──── Join Request ────────▶│                               │
    │                           │──── ParticipantAnnounce ────▶│
    │                           │◀─── KnownParticipantsList ────│
    │◀─── Ack ─────────────────│                               │
    │                           │                               │
    │──── Subscribe ───────────▶│──── Forward Subscribe ──────▶│
    │◀─── Subscribe Ack ───────│◀─── Subscribe Ack ──────────│
```

### 6.3 配置示例

#### 6.3.1 Registry配置
```yaml
# RegistryConfiguration.yaml
schemaVersion: "1"
description: "SIL Kit Registry Configuration"

middleware:
  enableDomainSockets: true
  listenUri: "silkit://localhost:8500"

logging:
  level: "Info"
  sinks:
    - type: "stdout"
```

#### 6.3.2 Participant配置
```yaml
# ParticipantConfiguration.yaml
schemaVersion: "1"
participantName: "CanNode1"

canControllers:
  - name: "CanController1"
    network: "CAN1"
    useTraceSinks:
      - "PcapSink"

middleware:
  registryUri: "silkit://localhost:8500"
  enableDomainSockets: true

logging:
  level: "Debug"

healthCheck:
  softResponseTimeout: 5000ms
  hardResponseTimeout: 10000ms
```

---

## 7. 示例代码

### 7.1 基本CAN通信

```cpp
#include "silkit/SilKit.hpp"
#include "silkit/services/can/all.hpp"
#include <iostream>

using namespace SilKit;

int main(int argc, char** argv) {
    // 创建配置
    auto config = Config::ParticipantConfiguration::FromFile("config.yaml");
    
    // 创建参与者
    auto participant = SilKit::CreateParticipant(config, "CanNode1");
    
    // 创建CAN控制器
    auto* canController = participant->CreateCanController("CanCtrl1", "CAN1");
    
    // 注册接收回调
    canController->AddFrameHandler(
        [](ICanController* ctrl, const CanFrameEvent& event) {
            std::cout << "Received CAN frame: ID=" << event.frame.id 
                      << " DLC=" << event.frame.dlc << std::endl;
        },
        DirectionMask::RX
    );
    
    // 启动控制器
    canController->Start();
    
    // 创建并发送CAN帧
    CanFrame frame{};
    frame.id = 0x100;
    frame.dlc = 8;
    frame.data = {1, 2, 3, 4, 5, 6, 7, 8};
    
    canController->SendFrame(frame);
    
    return 0;
}
```

### 7.2 带生命周期的仿真

```cpp
#include "silkit/SilKit.hpp"
#include "silkit/services/orchestration/all.hpp"
#include <thread>
#include <chrono>

using namespace SilKit;

int main(int argc, char** argv) {
    auto config = Config::ParticipantConfiguration::FromFile("config.yaml");
    auto participant = SilKit::CreateParticipant(config, "LifecycleNode1");
    
    // 创建生命周期服务（协调模式）
    auto* lifecycle = participant->CreateLifecycleService(
        Services::Orchestration::LifecycleConfiguration{
            .operationMode = Services::Orchestration::OperationMode::Coordinated
        }
    );
    
    // 创建CAN控制器
    auto* canController = participant->CreateCanController("CanCtrl1", "CAN1");
    canController->Start();
    
    // 设置通信就绪回调
    lifecycle->SetCommunicationReadyHandler([](ILifecycleService* lifecycle) {
        std::cout << "Communication initialized" << std::endl;
    });
    
    // 启动生命周期
    lifecycle->StartLifecycle();
    
    // 创建时间同步服务
    auto timeSync = dynamic_cast<Services::Orchestration::ITimeSyncService*>(
        lifecycle->GetTimeSyncService()
    );
    
    // 设置仿真步骤处理器
    timeSync->SetSimulationStepHandler(
        [](Services::Orchestration::ITimeSyncService* timeSync,
           NanosecondsTime now, NanosecondsTime duration) {
            // 仿真逻辑
            std::cout << "Simulation step: now=" << now 
                      << " duration=" << duration << std::endl;
            
            // 模拟一些工作
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
        },
        NanosecondsTime{100000000}  // 100ms步长
    );
    
    // 等待生命周期完成
    auto finalState = lifecycle->WaitForLifecycleToComplete();
    std::cout << "Final state: " << static_cast<int>(finalState) << std::endl;
    
    return 0;
}
```

### 7.3 PubSub通信

```cpp
#include "silkit/SilKit.hpp"
#include "silkit/services/pubsub/all.hpp"

using namespace SilKit;

int main(int argc, char** argv) {
    auto config = Config::ParticipantConfiguration::FromFile("config.yaml");
    auto participant = SilKit::CreateParticipant(config, "PubSubNode1");
    
    // 定义发布规范
    Services::PubSub::PubSubSpec pubSpec{
        .topic = "sensor_data",
        .mediaType = "application/octet-stream",
        .labelList = {
            {"sensor_type", "temperature", Services::MatchingLabel::Kind::Mandatory}
        }
    };
    
    // 创建发布者
    auto* publisher = participant->CreateDataPublisher(
        "TempPublisher", pubSpec, 1);
    
    // 发布数据
    std::vector<uint8_t> data = {0x01, 0x02, 0x03, 0x04};
    publisher->Publish(Services::PubSub::ByteVector{data.data(), data.size()});
    
    return 0;
}
```

### 7.4 RPC服务

```cpp
#include "silkit/SilKit.hpp"
#include "silkit/services/rpc/all.hpp"

using namespace SilKit;

// RPC处理器
void HandleAddRequest(IRpcServer* server, 
                      const IRpcCallHandle* handle,
                      Services::Rpc::ByteVector data) {
    // 解析请求
    int a = data[0];
    int b = data[1];
    int result = a + b;
    
    // 返回结果
    std::vector<uint8_t> response = {static_cast<uint8_t>(result)};
    server->SubmitResult(handle, 
        Services::Rpc::ByteVector{response.data(), response.size()});
}

int main(int argc, char** argv) {
    auto config = Config::ParticipantConfiguration::FromFile("config.yaml");
    auto participant = SilKit::CreateParticipant(config, "RpcServerNode");
    
    // 创建RPC服务器
    Services::Rpc::RpcSpec spec{
        .functionName = "add",
        .mediaType = "application/octet-stream"
    };
    
    auto* server = participant->CreateRpcServer(
        "AddServer", spec, HandleAddRequest);
    
    return 0;
}
```

---

## 8. 构建与测试

### 8.1 构建要求

- **编译器**: GCC 9+, Clang 10+, MSVC 2019+
- **CMake**: 3.13+
- **C++标准**: C++17

### 8.2 构建步骤

```bash
# 1. 克隆仓库并初始化子模块
git clone https://github.com/vectorgrp/sil-kit.git
cd sil-kit
git submodule update --init --recursive

# 2. 创建构建目录
mkdir build
cd build

# 3. 配置CMake
cmake .. -DCMAKE_INSTALL_PREFIX=../install

# 4. 编译
cmake --build . -j$(nproc)

# 5. 安装（可选）
cmake --build . --target install
```

### 8.3 CMake选项

| 选项 | 默认值 | 描述 |
|------|--------|------|
| `SILKIT_BUILD_DEMOS` | ON | 构建演示程序 |
| `SILKIT_BUILD_TESTS` | ON | 构建测试 |
| `SILKIT_BUILD_UTILITIES` | ON | 构建工具程序 |
| `SILKIT_BUILD_DOCS` | OFF | 构建文档 |
| `SILKIT_BUILD_STATIC` | OFF | 编译为静态库 |
| `SILKIT_ENABLE_COVERAGE` | OFF | 启用覆盖率 |

### 8.4 测试

```bash
# 运行单元测试
ctest --output-on-failure

# 运行集成测试
./SilKitIntegrationTests

# 运行特定测试
./SilKitUnitTests --gtest_filter=*CanController*
```

### 8.5 清理构建

```bash
# 清理构建目录
rm -rf build/*

# 完全清理（包括生成的文件）
rm -rf build/
```

---

## 附录

### A. 术语表

| 术语 | 描述 |
|------|------|
| **Participant** | SIL Kit仿真系统中的独立节点 |
| **Registry** | 中央注册表，管理参与者连接和协调 |
| **Controller** | 总线控制器，管理特定总线的通信 |
| **Service** | 服务抽象，如PubSub、RPC |
| **Link** | 虚拟链路，连接参与者间的通信通道 |
| **Simulation Step** | 仿真步骤，虚拟时间推进的基本单位 |

### B. 协议版本

当前支持的协议版本通过 `CurrentProtocolVersion()` 获取，定义在 `ProtocolVersion.hpp` 中。

### C. 错误处理

SIL Kit使用异常机制进行错误处理，主要异常类型：

- `SilKitError`: 一般性错误
- `ConfigurationError`: 配置错误
- `SilKitRuntimeError`: 运行时错误

---

*文档生成日期: 2024*
*SIL Kit版本: 请参考项目根目录的版本信息*
