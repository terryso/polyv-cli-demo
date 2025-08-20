# Polyv CLI Fullstack Architecture Document

## Introduction

This document outlines the complete fullstack architecture for Polyv CLI, including backend systems, frontend implementation, and their integration. It serves as the single source of truth for AI-driven development, ensuring consistency across the entire technology stack.

This unified approach combines what would traditionally be separate backend and frontend architecture documents, streamlining the development process for modern fullstack applications where these concerns are increasingly intertwined.

### Starter Template or Existing Project

**Decision:** N/A - Greenfield project

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-08-20 | v1.0 | 初始架构文档创建 | Winston (Architect Agent) |

---

## High Level Architecture

### Technical Summary

Polyv CLI是一个基于Node.js/TypeScript的命令行工具，采用单体应用架构，通过npm包分发。该工具主要与Polyv OpenAPI进行交互，支持多环境和多账号管理，提供批量操作能力。架构重点关注配置管理的安全性、API客户端的稳健性、并发控制机制以及详细的日志和错误处理系统。

### Platform and Infrastructure Choice

**Platform:** Node.js CLI Tool  
**Key Services:** npm registry, local file system, Polyv OpenAPI  
**Deployment Host and Regions:** npm registry (global), user local machines  

### Repository Structure

**Structure:** Monorepo  
**Monorepo Tool:** npm workspaces  
**Package Organization:** 单一CLI包结构，内部模块化组织  

由于CLI工具相对简单且功能集中，采用单一包的monorepo结构，使用npm workspaces管理内部模块。

### High Level Architecture Diagram

```mermaid
graph TD
    A[用户] --> B[polyv-cli Command]
    B --> C[配置管理模块]
    B --> D[命令处理模块]
    D --> E[API客户端模块]
    E --> F[Polyv OpenAPI]
    D --> G[批量操作调度]
    G --> H[并发控制]
    D --> I[日志系统]
    C --> J[本地配置文件]
    C --> K[系统密钥存储]
    I --> L[操作日志文件]
```

### Architectural Patterns

- **Command Pattern：** CLI命令解析和执行 - _Rationale:_ 清晰的命令组织结构，易于扩展新命令
- **Repository Pattern：** 配置数据访问抽象 - _Rationale:_ 支持不同存储方式（文件、密钥库），便于测试
- **Factory Pattern：** API客户端实例创建 - _Rationale:_ 根据环境和账号动态创建不同配置的客户端
- **Strategy Pattern：** 不同操作的执行策略 - _Rationale:_ 单个操作vs批量操作的不同处理逻辑
- **Observer Pattern：** 进度反馈机制 - _Rationale:_ 批量操作的实时进度更新

---

## Tech Stack

### Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|-----------|
| CLI Language | TypeScript | ^5.0.0 | CLI工具开发语言 | 强类型支持，减少运行时错误，优秀的npm生态 |
| Runtime | Node.js | ^18.0.0 | JavaScript运行时环境 | 跨平台支持，丰富的包生态，JSON原生支持 |
| CLI Framework | Commander.js | ^11.0.0 | 命令行参数解析 | 简洁易用，TypeScript支持完善，社区活跃 |
| HTTP Client | axios | ^1.6.0 | API请求客户端 | 错误处理完善，拦截器支持，请求重试机制 |
| Config Management | js-yaml | ^4.1.0 | YAML配置文件解析 | 人类友好的配置格式，支持注释 |
| Secure Storage | node-keytar | ^7.9.0 | 敏感信息安全存储 | 系统级密钥存储，跨平台支持 |
| Logging | winston | ^3.10.0 | 结构化日志记录 | 多级日志，文件轮转，灵活配置 |
| Concurrency Control | p-limit | ^5.0.0 | 并发请求控制 | 防止API限制，精确控制并发数 |
| Progress Display | cli-progress | ^3.12.0 | 进度条显示 | 批量操作进度反馈，用户体验优化 |
| Unit Testing | Jest | ^29.0.0 | 单元测试框架 | TypeScript支持，丰富的断言库 |
| Integration Testing | supertest | ^6.3.0 | API测试工具 | HTTP请求测试，与Jest集成良好 |
| Code Quality | ESLint | ^8.50.0 | 代码质量检查 | TypeScript支持，可配置规则 |
| Code Formatting | Prettier | ^3.0.0 | 代码格式化 | 一致的代码风格，自动格式化 |
| Build Tool | tsx | ^4.0.0 | TypeScript执行器 | 开发时快速执行，无需预编译 |
| Package Manager | npm | ^9.0.0 | 依赖管理和发布 | Node.js标配，npm registry发布 |
| Error Handling | @types/node | ^20.0.0 | Node.js类型定义 | TypeScript开发必需 |

---

## Data Models

### PolyvAccount
**Purpose:** 管理Polyv开发者账号信息，支持多账号配置

**Key Attributes:**
- id: string - 账号唯一标识符
- name: string - 账号显示名称
- appId: string - Polyv应用ID
- appSecret: string - 应用密钥（加密存储）
- userId: string - 用户ID
- environment: string - 所属环境（prod/test）
- baseUrl: string - API基础URL
- isDefault: boolean - 是否为默认账号
- createdAt: Date - 创建时间
- lastUsed: Date - 最后使用时间

#### TypeScript Interface
```typescript
interface PolyvAccount {
  id: string;
  name: string;
  appId: string;
  appSecret: string; // 实际存储时会加密
  userId: string;
  environment: 'prod' | 'test';
  baseUrl: string;
  isDefault: boolean;
  createdAt: Date;
  lastUsed: Date;
}
```

#### Relationships
- 一个账号属于一个环境
- 一个环境可以有多个账号
- 只能有一个默认账号（全局）

---

### PolyvEnvironment
**Purpose:** 管理不同环境配置（生产、测试环境）

**Key Attributes:**
- name: string - 环境名称（prod/test）
- displayName: string - 环境显示名称
- baseUrl: string - 环境API基础URL
- description: string - 环境描述
- isActive: boolean - 是否激活

#### TypeScript Interface
```typescript
interface PolyvEnvironment {
  name: 'prod' | 'test';
  displayName: string;
  baseUrl: string;
  description: string;
  isActive: boolean;
}
```

#### Relationships
- 一个环境可以关联多个账号
- 环境配置影响API请求的目标地址

---

### PolyvChannel
**Purpose:** 直播频道信息模型，对应Polyv API返回的频道数据

**Key Attributes:**
- channelId: string - 频道唯一ID
- name: string - 频道名称
- description: string - 频道描述
- status: string - 频道状态
- coverImage: string - 封面图片URL
- playUrl: string - 播放地址
- accountId: string - 所属账号ID
- createdAt: Date - 创建时间
- updatedAt: Date - 更新时间
- settings: object - 频道配置设置

#### TypeScript Interface
```typescript
interface PolyvChannel {
  channelId: string;
  name: string;
  description?: string;
  status: 'active' | 'inactive' | 'deleted';
  coverImage?: string;
  playUrl: string;
  accountId: string;
  createdAt: Date;
  updatedAt: Date;
  settings: PolyvChannelSettings;
}

interface PolyvChannelSettings {
  allowRecord: boolean;
  maxViewer: number;
  isPublic: boolean;
  [key: string]: any; // 扩展配置
}
```

#### Relationships
- 每个频道属于一个账号
- 频道操作历史关联到操作日志

---

### OperationLog
**Purpose:** 记录所有CLI操作的详细日志，用于审计和问题排查

**Key Attributes:**
- id: string - 日志记录唯一ID
- timestamp: Date - 操作时间戳
- operation: string - 操作类型
- accountId: string - 执行操作的账号ID
- targetResource: string - 操作目标资源
- parameters: object - 操作参数
- result: string - 操作结果状态
- errorMessage: string - 错误信息（如有）
- duration: number - 操作耗时（毫秒）

#### TypeScript Interface
```typescript
interface OperationLog {
  id: string;
  timestamp: Date;
  operation: 'create' | 'delete' | 'update' | 'query' | 'batch-create' | 'batch-delete';
  accountId: string;
  targetResource: string; // 如 'channel', 'config'
  parameters: Record<string, any>;
  result: 'success' | 'failed' | 'partial';
  errorMessage?: string;
  duration: number;
}
```

#### Relationships
- 每条日志关联一个账号
- 批量操作可能产生多条相关日志记录

---

### BatchOperation
**Purpose:** 批量操作的状态跟踪和进度管理

**Key Attributes:**
- id: string - 批量操作唯一ID
- type: string - 操作类型
- accountIds: string[] - 涉及的账号列表
- totalCount: number - 总操作数量
- completedCount: number - 已完成数量
- successCount: number - 成功数量
- failedCount: number - 失败数量
- status: string - 整体状态
- startTime: Date - 开始时间
- endTime: Date - 结束时间
- results: object[] - 详细结果列表

#### TypeScript Interface
```typescript
interface BatchOperation {
  id: string;
  type: 'batch-create' | 'batch-delete' | 'batch-update' | 'cross-account';
  accountIds: string[];
  totalCount: number;
  completedCount: number;
  successCount: number;
  failedCount: number;
  status: 'pending' | 'running' | 'completed' | 'failed' | 'cancelled';
  startTime: Date;
  endTime?: Date;
  results: BatchOperationResult[];
}

interface BatchOperationResult {
  resourceId: string;
  accountId: string;
  status: 'success' | 'failed';
  errorMessage?: string;
  data?: any;
}
```

#### Relationships
- 关联多个账号和操作日志
- 支持断点续传功能

---

## API Specification

基于现有的Polyv OpenAPI文档，以下是CLI工具将要集成的API规范：

### Polyv OpenAPI Integration Specification

```yaml
openapi: 3.0.0
info:
  title: Polyv CLI - Polyv OpenAPI Integration
  version: 1.0.0
  description: Polyv CLI工具与Polyv OpenAPI的集成规范，基于实际API文档
servers:
  - url: https://api.polyv.net/live
    description: Polyv生产环境API
  - url: https://dev-api.polyv.net/live
    description: Polyv测试环境API（如果可用）

components:
  securitySchemes:
    PolyvSignature:
      type: apiKey
      in: query
      name: sign
      description: |
        Polyv签名认证机制：
        1. 将所有非空请求参数按key字典顺序排列
        2. 拼接为 key1value1key2value2...keyNvalueN
        3. 首尾加上appSecret: appSecret + params + appSecret
        4. 计算MD5并转大写作为sign值

  parameters:
    CommonAuth:
      - name: appId
        in: query
        required: true
        schema:
          type: string
        description: 账号appId
      - name: timestamp
        in: query
        required: true
        schema:
          type: integer
          format: int64
        description: 13位毫秒级时间戳，3分钟内有效
      - name: sign
        in: query
        required: true
        schema:
          type: string
        description: 32位大写MD5签名值

  schemas:
    PolyvResponse:
      type: object
      properties:
        code:
          type: integer
          description: 状态码，200为成功
        status:
          type: string
          enum: [success, error]
          description: 响应状态
        message:
          type: string
          description: 响应描述信息
        requestId:
          type: string
          description: 请求唯一ID
        success:
          type: boolean
          description: 是否成功响应
        data:
          type: object
          description: 响应数据
        error:
          type: object
          description: 错误信息

    ChannelCreateRequest:
      type: object
      required:
        - name
        - newScene  
        - template
      properties:
        name:
          type: string
          maxLength: 100
          description: 直播名称
        newScene:
          type: string
          enum: [topclass, double, train, alone, seminar, guide]
          description: 直播场景
        template:
          type: string
          enum: [ppt, portrait_ppt, alone, portrait_alone, topclass, portrait_topclass, seminar]
          description: 直播模板
        channelPasswd:
          type: string
          minLength: 6
          maxLength: 16
          description: 讲师登录密码
        pureRtcEnabled:
          type: string
          enum: [Y, N]
          description: 直播延迟设置
        type:
          type: string
          enum: [normal, transmit, receive]
          description: 转播类型
        linkMicLimit:
          type: integer
          maximum: 16
          description: 连麦人数限制
        startTime:
          type: integer
          format: int64
          description: 开始时间戳
        endTime:
          type: integer
          format: int64
          description: 结束时间戳

    ChannelCreateResponse:
      type: object
      properties:
        channelId:
          type: integer
          description: 频道ID
        userId:
          type: string
          description: POLYV用户ID
        channelPasswd:
          type: string
          description: 讲师登录密码
        seminarHostPassword:
          type: string
          description: 研讨会主持人密码
        seminarAttendeePassword:
          type: string
          description: 研讨会参会人密码

    BatchDeleteRequest:
      type: object
      required:
        - channelIds
      properties:
        channelIds:
          type: array
          items:
            type: integer
          maxItems: 100
          description: 频道ID列表，每次最多100个

paths:
  /v4/channel/create:
    post:
      summary: 创建频道
      description: 根据直播默认模板创建频道
      parameters:
        - $ref: '#/components/parameters/CommonAuth'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ChannelCreateRequest'
            examples:
              basic_channel:
                summary: 基础频道创建
                value:
                  name: "Polyv CLI 测试频道"
                  newScene: "topclass"
                  template: "ppt"
                  pureRtcEnabled: "N"
                  type: "normal"
                  linkMicLimit: 6
      responses:
        '200':
          description: 频道创建成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/PolyvResponse'
                  - type: object
                    properties:
                      data:
                        $ref: '#/components/schemas/ChannelCreateResponse'

  /v3/channel/basic/batch-delete:
    post:
      summary: 批量删除频道
      description: 批量删除直播频道，全部成功或全部失败
      parameters:
        - $ref: '#/components/parameters/CommonAuth'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BatchDeleteRequest'
            examples:
              batch_delete:
                summary: 批量删除示例
                value:
                  channelIds: [2306561, 2306565]
      responses:
        '200':
          description: 批量删除成功
          content:
            application/json:
              schema:
                allOf:
                  - $ref: '#/components/schemas/PolyvResponse'
                  - type: object
                    properties:
                      data:
                        type: boolean
                        description: 删除结果

  /v3/channel/basic/info:
    get:
      summary: 获取频道详情
      parameters:
        - $ref: '#/components/parameters/CommonAuth'
        - name: channelId
          in: query
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 频道详情获取成功

  /v3/channel/basic/list:
    get:
      summary: 获取频道列表
      parameters:
        - $ref: '#/components/parameters/CommonAuth'
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: 频道列表获取成功
```

**关键集成要点：**

1. **签名机制实现**：
   - 基于实际的MD5签名算法
   - 按字典序排序参数
   - appSecret首尾拼接后计算MD5大写

2. **API版本差异**：
   - 频道创建使用v4接口（较新）
   - 批量删除使用v3接口（较旧）
   - 需要适配不同版本的响应格式

3. **请求格式**：
   - GET请求：认证参数在URL query中
   - POST请求：认证参数在URL，业务参数在JSON body中
   - Content-Type: application/json

4. **错误处理策略**：
   - 统一的响应格式（code, status, message）
   - 批量操作为全成功或全失败模式
   - 详细的错误代码和描述

---

## Components

基于架构模式、技术栈和实际Polyv API规范，以下是CLI工具的核心组件设计：

### CLI Command Handler
**Responsibility:** 处理命令行输入，解析参数，路由到相应的业务逻辑

**Key Interfaces:**
- `execute(args: string[]): Promise<void>` - 命令执行入口
- `validateArgs(args: ParsedArgs): ValidationResult` - 参数验证
- `showHelp(): void` - 帮助信息显示

**Dependencies:** ConfigManager, Logger,业务Service层

**Technology Stack:** Commander.js作为CLI框架，TypeScript类型安全，支持子命令和参数解析

---

### Config Manager
**Responsibility:** 管理多环境、多账号配置，处理敏感信息的安全存储

**Key Interfaces:**
- `loadConfig(): Promise<AppConfig>` - 加载完整配置
- `saveAccount(account: PolyvAccount): Promise<void>` - 保存账号配置
- `getAccount(id: string): Promise<PolyvAccount>` - 获取账号信息
- `validateConfig(): ValidationResult` - 配置验证

**Dependencies:** FileSystem, node-keytar (安全存储), js-yaml (配置解析)

**Technology Stack:** 
- YAML配置文件存储非敏感信息
- node-keytar系统密钥库存储appSecret
- 内存缓存提升性能

---

### Polyv API Client
**Responsibility:** 封装所有与Polyv OpenAPI的交互，处理签名认证和请求/响应

**Key Interfaces:**
- `createChannel(account: PolyvAccount, data: ChannelCreateRequest): Promise<Channel>` 
- `batchDeleteChannels(account: PolyvAccount, channelIds: number[]): Promise<boolean>`
- `getChannelList(account: PolyvAccount, options: ListOptions): Promise<ChannelList>`
- `getChannelDetail(account: PolyvAccount, channelId: number): Promise<Channel>`

**Dependencies:** axios (HTTP客户端), crypto (签名计算), Logger

**Technology Stack:** 
- axios配置拦截器处理认证和错误
- 内置签名算法实现（MD5 + 字典排序）
- 支持请求重试和超时配置

```typescript
class PolyvApiClient {
  private buildSignature(params: Record<string, any>, appSecret: string): string {
    // 1. 过滤空值参数
    const validParams = Object.entries(params)
      .filter(([_, value]) => value !== null && value !== undefined && value !== '')
      .sort(([a], [b]) => a.localeCompare(b)); // 2. 字典排序
    
    // 3. 拼接key-value
    const paramString = validParams.map(([key, value]) => `${key}${value}`).join('');
    
    // 4. 首尾加appSecret并计算MD5
    const signString = `${appSecret}${paramString}${appSecret}`;
    return crypto.createHash('md5').update(signString, 'utf8').digest('hex').toUpperCase();
  }
}
```

---

### Batch Operation Manager
**Responsibility:** 管理批量操作的执行、进度跟踪和错误处理

**Key Interfaces:**
- `executeBatchOperation<T>(operation: BatchOperation<T>): Promise<BatchResult<T>>`
- `trackProgress(operationId: string): Observable<ProgressUpdate>`
- `pauseOperation(operationId: string): Promise<void>`
- `resumeOperation(operationId: string): Promise<void>`

**Dependencies:** p-limit (并发控制), EventEmitter (进度通知), Logger

**Technology Stack:**
- p-limit控制并发数量（默认5个）
- 事件驱动的进度反馈机制
- 支持断点续传和错误恢复

---

### Cross-Account Coordinator
**Responsibility:** 协调跨账号的批量操作，管理多账号并发执行

**Key Interfaces:**
- `executeCrossAccountOperation(accounts: string[], operation: Operation): Promise<CrossAccountResult>`
- `validateAccountPermissions(accounts: string[]): Promise<ValidationResult>`
- `aggregateResults(accountResults: AccountResult[]): CrossAccountSummary`

**Dependencies:** BatchOperationManager, PolyvApiClient, Logger

**Technology Stack:** 
- 每个账号独立的操作队列
- 账号级别的错误隔离
- 统一的结果聚合和报告

---

### Progress Reporter
**Responsibility:** 提供实时的操作进度反馈和用户界面更新

**Key Interfaces:**
- `startProgress(total: number, description: string): ProgressBar`
- `updateProgress(current: number, message?: string): void`
- `completeProgress(summary: OperationSummary): void`

**Dependencies:** cli-progress, EventEmitter

**Technology Stack:**
- cli-progress提供终端进度条
- 支持多种进度显示格式
- 实时速度和剩余时间估算

---

### Logger Service
**Responsibility:** 结构化日志记录，支持多级别和文件轮转

**Key Interfaces:**
- `info(message: string, meta?: object): void`
- `error(message: string, error?: Error, meta?: object): void`
- `audit(operation: string, details: AuditDetails): void`

**Dependencies:** winston, file system

**Technology Stack:**
- winston多传输器配置
- 文件轮转（10MB单文件，保留7天）
- JSON格式结构化日志

---

### Error Handler
**Responsibility:** 统一的错误处理、重试逻辑和用户友好的错误提示

**Key Interfaces:**
- `handleApiError(error: AxiosError): ProcessedError`
- `shouldRetry(error: ProcessedError): boolean`
- `getUserFriendlyMessage(error: ProcessedError): string`

**Dependencies:** Logger, i18n (可选)

**Technology Stack:**
- 错误分类和标准化处理
- 指数退避重试策略
- 用户友好的错误消息映射

### Component Diagrams

```mermaid
graph TB
    CLI[CLI Command Handler] --> Config[Config Manager]
    CLI --> Batch[Batch Operation Manager]
    CLI --> CrossAccount[Cross-Account Coordinator]
    
    Config --> KeyStore[System Keystore<br/>node-keytar]
    Config --> FileSystem[YAML Config Files]
    
    Batch --> API[Polyv API Client]
    Batch --> Progress[Progress Reporter]
    CrossAccount --> API
    
    API --> HTTP[axios HTTP Client]
    API --> Signature[MD5 Signature Engine]
    
    Batch --> Logger[Logger Service]
    API --> ErrorHandler[Error Handler]
    ErrorHandler --> Logger
    
    Progress --> Terminal[CLI Progress Bar]
    Logger --> FileSystem
    
    subgraph "External Dependencies"
        Polyv[Polyv OpenAPI]
        System[System Keystore]
    end
    
    HTTP --> Polyv
    KeyStore --> System
```

---

## External APIs

基于PRD需求和组件设计分析，Polyv CLI工具需要集成以下外部API服务：

### Polyv Live OpenAPI
- **Purpose:** 核心业务功能，提供直播频道管理的所有操作
- **Documentation:** 已存在于docs/api目录，包含完整的接口文档
- **Base URL(s):** 
  - 生产环境：`https://api.polyv.net/live`
  - 测试环境：`https://dev-api.polyv.net/live` (如果可用)
- **Authentication:** 自定义签名认证（MD5 + 字典排序 + appSecret）
- **Rate Limits:** 接口调用有频率限制，具体限制需参考Polyv文档

**Key Endpoints Used:**
- `POST /v4/channel/create` - 创建单个频道
- `POST /v3/channel/basic/batch-delete` - 批量删除频道  
- `GET /v3/channel/basic/list` - 获取频道列表
- `GET /v3/channel/basic/info` - 获取频道详情
- `PUT /v3/channel/basic/update` - 更新频道信息
- `GET /v3/account/info` - 获取账号信息和配额

**Integration Notes:** 
- 需要处理v3和v4接口版本差异
- 批量删除为全成功或全失败模式
- 签名算法复杂，需要精确实现
- 支持生产和测试环境切换

---

### System Keystore APIs
- **Purpose:** 安全存储敏感信息（appSecret等）
- **Documentation:** node-keytar library documentation
- **Base URL(s):** 本地系统密钥库服务
- **Authentication:** 系统级认证，基于用户登录凭证
- **Rate Limits:** 无网络限制，但有系统级访问控制

**Key Endpoints Used:**
- `keytar.setPassword(service, account, password)` - 存储密钥
- `keytar.getPassword(service, account)` - 获取密钥
- `keytar.deletePassword(service, account)` - 删除密钥
- `keytar.findCredentials(service)` - 查找凭证

**Integration Notes:**
- 跨平台兼容性（Windows Credential Store, macOS Keychain, Linux Secret Service）
- 错误处理需要考虑权限不足的情况
- 服务名称使用 `polyv-cli` 标识符
- 账号名称使用配置中的账号ID

---

## Core Workflows

使用序列图展示Polyv CLI工具的关键用户流程，包括正常流程和错误处理路径：

### 用户配置账号工作流

```mermaid
sequenceDiagram
    participant User
    participant CLI as CLI Handler
    participant Config as Config Manager
    participant Keystore as System Keystore
    participant Polyv as Polyv API
    
    User->>CLI: polyv-cli config add-account
    CLI->>CLI: 解析命令参数
    CLI->>User: 提示输入账号信息
    User->>CLI: 输入 appId, appSecret, userId
    CLI->>Config: validateAccountData()
    Config->>CLI: 验证结果
    
    alt 验证通过
        CLI->>Keystore: 安全存储 appSecret
        Keystore->>CLI: 存储成功
        CLI->>Polyv: 测试API连接
        Polyv->>CLI: 连接测试响应
        
        alt API连接成功
            CLI->>Config: saveAccountConfig()
            Config->>CLI: 保存成功
            CLI->>User: ✅ 账号配置成功
        else API连接失败
            CLI->>Keystore: 删除已存储的密钥
            CLI->>User: ❌ API连接失败，请检查密钥
        end
    else 验证失败
        CLI->>User: ❌ 输入数据格式错误
    end
```

### 批量频道创建工作流

```mermaid
sequenceDiagram
    participant User
    participant CLI as CLI Handler
    participant Batch as Batch Manager
    participant Progress as Progress Reporter
    participant API as Polyv API Client
    participant Polyv as Polyv API
    
    User->>CLI: polyv-cli channel create-batch --file channels.csv --account prod
    CLI->>CLI: 解析CSV文件
    CLI->>Batch: executeBatchCreate(account, channelList)
    Batch->>Progress: startProgress(total=10, "创建频道")
    
    loop 对每个频道（并发控制：5个）
        Batch->>API: createChannel(account, channelData)
        API->>Polyv: POST /v4/channel/create
        
        alt 单个创建成功
            Polyv->>API: 成功响应
            API->>Batch: 创建结果
            Batch->>Progress: updateProgress(+1, "已完成频道X")
        else 单个创建失败
            Polyv->>API: 错误响应
            API->>Batch: 错误信息
            Batch->>Progress: updateProgress(+1, "频道X创建失败")
            Note over Batch: 继续处理其他频道（不中断）
        end
    end
    
    Batch->>Progress: completeProgress(summary)
    Batch->>CLI: 批量操作结果
    CLI->>User: 📊 批量创建完成<br/>成功: 8/10, 失败: 2/10<br/>详细报告已保存
```

---

## Database Schema

由于Polyv CLI是一个命令行工具，不需要传统的数据库，但需要本地数据存储来管理配置、缓存和日志。以下是本地存储的数据结构设计：

### 配置文件结构 (~/.polyv-cli/config.yaml)

```yaml
# Polyv CLI 配置文件
version: "1.0"
lastUpdated: "2025-08-20T10:30:00Z"

# 全局设置
global:
  defaultAccount: "prod-main"
  defaultEnvironment: "prod"
  logLevel: "info"
  maxConcurrency: 5
  requestTimeout: 30000
  enableVersionCheck: true

# 环境配置
environments:
  prod:
    name: "production"
    displayName: "生产环境"
    baseUrl: "https://api.polyv.net/live"
    description: "Polyv生产环境API"
    isActive: true
  test:
    name: "test"
    displayName: "测试环境"
    baseUrl: "https://dev-api.polyv.net/live"
    description: "Polyv测试环境API"
    isActive: true

# 账号配置 (敏感信息存储在系统密钥库中)
accounts:
  - id: "prod-main"
    name: "生产主账号"
    appId: "frlr1zazn3"
    userId: "1b448be323"
    environment: "prod"
    isDefault: true
    createdAt: "2025-08-20T09:00:00Z"
    lastUsed: "2025-08-20T10:25:00Z"
    # appSecret 存储在系统密钥库中
```

### 系统密钥库存储结构 (node-keytar)

```typescript
// 密钥库存储格式
interface KeystoreEntry {
  service: "polyv-cli";
  account: string; // 账号ID，如 "prod-main"
  password: string; // JSON字符串，包含敏感信息
}

// 存储的敏感信息结构
interface StoredCredentials {
  appSecret: string;
  createdAt: string;
  encryptionVersion: number; // 用于未来的加密升级
}
```

### 操作日志文件结构 (~/.polyv-cli/logs/operations.log)

```json
{
  "timestamp": "2025-08-20T10:30:15.123Z",
  "level": "info",
  "operation": "channel-create",
  "message": "频道创建成功",
  "accountId": "prod-main",
  "targetResource": "channel",
  "requestId": "847f0716fa76461baf8979aaa4415dc3",
  "parameters": {
    "name": "测试频道",
    "newScene": "topclass",
    "template": "ppt"
  },
  "result": {
    "status": "success",
    "channelId": 2614804,
    "duration": 1250
  },
  "meta": {
    "cliVersion": "1.0.0",
    "environment": "prod",
    "command": "polyv-cli channel create --name '测试频道' --account prod-main"
  }
}
```

---

## Frontend Architecture

由于Polyv CLI是一个纯命令行工具，没有传统的Web前端界面，但CLI本身就是用户界面层。以下是CLI用户界面架构的详细设计：

### CLI界面组件架构

#### Command Interface Layer
**Responsibility:** 命令行参数解析、命令路由和用户输入处理

```typescript
// CLI命令接口架构
interface CommandInterface {
  name: string;
  description: string;
  aliases?: string[];
  options: CommandOption[];
  subcommands?: CommandInterface[];
  handler: CommandHandler;
}

// 命令组织结构
const CLI_STRUCTURE = {
  'polyv-cli': {
    commands: {
      'config': {
        subcommands: ['init', 'add-account', 'list', 'remove', 'set-default'],
        options: ['--format', '--verbose']
      },
      'channel': {
        subcommands: ['create', 'delete', 'update', 'list', 'show', 'create-batch', 'delete-batch'],
        options: ['--account', '--env', '--format', '--force', '--dry-run']
      }
    }
  }
};
```

#### Output Formatting Layer
**Responsibility:** 格式化输出显示，支持多种输出格式

```typescript
// 输出格式化组件
class OutputFormatter {
  // 表格格式输出
  formatTable(data: any[], columns: string[]): string {
    const table = new Table({
      head: columns,
      style: { 
        head: ['cyan'], 
        border: ['grey'] 
      }
    });
    
    data.forEach(row => {
      table.push(columns.map(col => row[col] || ''));
    });
    
    return table.toString();
  }
  
  // JSON格式输出
  formatJson(data: any, pretty: boolean = true): string {
    return pretty ? JSON.stringify(data, null, 2) : JSON.stringify(data);
  }
}
```

#### Interactive Input Layer
**Responsibility:** 处理用户交互输入、确认提示和参数收集

```typescript
// 交互式输入组件
class InteractiveInput {
  // 文本输入
  async prompt(message: string, defaultValue?: string): Promise<string> {
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });
    
    return new Promise((resolve) => {
      const promptMessage = defaultValue 
        ? `${message} (${defaultValue}): `
        : `${message}: `;
        
      rl.question(promptMessage, (answer) => {
        rl.close();
        resolve(answer.trim() || defaultValue || '');
      });
    });
  }
  
  // 确认提示
  async confirm(message: string, defaultYes: boolean = false): Promise<boolean> {
    const suffix = defaultYes ? ' [Y/n]' : ' [y/N]';
    const answer = await this.prompt(message + suffix);
    
    if (!answer) return defaultYes;
    return answer.toLowerCase().startsWith('y');
  }
}
```

---

## Backend Architecture

虽然Polyv CLI是一个客户端工具，但它的"后端"是指CLI工具的核心业务逻辑层、服务层和数据处理层。以下是这些后端组件的详细架构设计：

### Service Architecture

#### Core Business Services

```typescript
// 频道管理服务
class ChannelService {
  constructor(
    private apiClient: PolyvApiClient,
    private configManager: ConfigManager,
    private logger: LoggerService,
    private cache: CacheService
  ) {}

  // 创建单个频道
  async createChannel(
    accountId: string, 
    channelData: ChannelCreateRequest
  ): Promise<ChannelCreateResult> {
    const account = await this.configManager.getAccount(accountId);
    
    // 验证账号权限和配额
    await this.validateChannelCreation(account);
    
    // 执行创建操作
    const result = await this.apiClient.createChannel(account, channelData);
    
    // 记录操作日志
    await this.logger.audit('channel-create', {
      accountId,
      channelId: result.channelId,
      channelName: channelData.name,
      result: 'success'
    });
    
    // 清除相关缓存
    await this.cache.invalidatePattern(`channels:${accountId}:*`);
    
    return result;
  }
  
  // 批量创建频道
  async batchCreateChannels(
    accountId: string,
    channelsData: ChannelCreateRequest[],
    options: BatchOptions
  ): Promise<BatchOperationResult> {
    const batchManager = new BatchOperationManager(this.apiClient);
    
    return await batchManager.executeBatch({
      operation: 'create',
      accountId,
      data: channelsData,
      concurrency: options.concurrency || 5,
      continueOnError: options.continueOnError !== false
    });
  }
}
```

### Data Access Layer

```typescript
// 仓储模式实现
class ConfigRepository {
  private configPath: string;
  private backupManager: BackupManager;
  
  constructor() {
    this.configPath = path.join(os.homedir(), '.polyv-cli', 'config.yaml');
    this.backupManager = new BackupManager();
  }
  
  async load(): Promise<AppConfig> {
    try {
      if (!fs.existsSync(this.configPath)) {
        return this.createDefaultConfig();
      }
      
      const configContent = await fs.readFile(this.configPath, 'utf8');
      const config = yaml.parse(configContent) as AppConfig;
      
      // 验证配置结构
      const validation = this.validateConfig(config);
      if (!validation.valid) {
        throw new ConfigError('配置文件格式错误', validation.errors);
      }
      
      return config;
    } catch (error) {
      // 尝试从备份恢复
      return await this.recoverFromBackup(error);
    }
  }
  
  async save(config: AppConfig): Promise<void> {
    // 保存前备份现有配置
    await this.backupManager.createBackup(this.configPath, 'before-save');
    
    // 更新时间戳
    config.lastUpdated = new Date().toISOString();
    
    // 原子性写入
    const tempPath = `${this.configPath}.tmp`;
    const configContent = yaml.stringify(config, {
      indent: 2,
      quotingType: '"'
    });
    
    await fs.writeFile(tempPath, configContent, 'utf8');
    await fs.rename(tempPath, this.configPath);
    
    // 设置文件权限 (仅所有者可读写)
    await fs.chmod(this.configPath, 0o600);
  }
}
```

---

## Unified Project Structure

基于Node.js/TypeScript CLI工具的特性和技术栈选择，以下是Polyv CLI工具的完整项目结构：

```plaintext
polyv-cli-demo/
├── .github/                          # CI/CD工作流
│   └── workflows/
│       ├── ci.yml                    # 持续集成流程
│       ├── release.yml               # 发布流程
│       └── test.yml                  # 自动化测试
├── bin/                              # 可执行文件
│   ├── polyv-cli                     # Unix/Linux可执行文件
│   └── polyv-cli.cmd                 # Windows批处理文件
├── src/                              # 源代码目录
│   ├── commands/                     # CLI命令实现
│   │   ├── config/                   # 配置管理命令
│   │   ├── channel/                  # 频道管理命令
│   │   ├── test/                     # 测试命令
│   │   └── index.ts                  # 命令注册中心
│   ├── services/                     # 业务逻辑服务层
│   │   ├── channel.service.ts        # 频道管理服务
│   │   ├── config.service.ts         # 配置管理服务
│   │   ├── auth.service.ts           # 认证服务
│   │   └── index.ts                  # 服务导出
│   ├── repositories/                 # 数据访问层
│   │   ├── config.repository.ts      # 配置数据仓储
│   │   ├── credential.repository.ts  # 凭证数据仓储
│   │   └── index.ts                  # 仓储导出
│   ├── clients/                      # 外部API客户端
│   │   ├── polyv-api.client.ts       # Polyv API客户端
│   │   └── index.ts                  # 客户端导出
│   ├── core/                         # 核心组件
│   │   ├── batch-manager.ts          # 批量操作管理器
│   │   ├── progress-reporter.ts      # 进度报告器
│   │   ├── error-handler.ts          # 错误处理器
│   │   └── index.ts                  # 核心组件导出
│   ├── types/                        # TypeScript类型定义
│   │   ├── config.types.ts           # 配置相关类型
│   │   ├── api.types.ts              # API相关类型
│   │   └── index.ts                  # 类型导出
│   ├── utils/                        # 通用工具函数
│   │   ├── crypto.ts                 # 加密相关工具
│   │   ├── file.ts                   # 文件操作工具
│   │   └── index.ts                  # 工具函数导出
│   ├── cli.ts                        # CLI应用主入口
│   └── index.ts                      # 模块导出入口
├── tests/                            # 测试代码
│   ├── unit/                         # 单元测试
│   ├── integration/                  # 集成测试
│   ├── e2e/                          # 端到端测试
│   └── fixtures/                     # 测试数据
├── docs/                             # 项目文档
│   ├── api/                          # API文档 (已存在)
│   ├── architecture.md               # 架构文档 (此文件)
│   ├── prd.md                        # 产品需求文档 (已存在)
│   └── user-guide.md                 # 用户指南
├── examples/                         # 使用示例
├── scripts/                          # 构建和部署脚本
├── package.json                      # npm包配置
├── tsconfig.json                     # TypeScript配置
└── README.md                         # 项目说明
```

### 关键文件配置示例

#### package.json
```json
{
  "name": "polyv-cli",
  "version": "1.0.0",
  "description": "Polyv直播频道管理CLI工具",
  "bin": {
    "polyv-cli": "./bin/polyv-cli"
  },
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "dev": "tsx src/cli.ts",
    "test": "jest",
    "lint": "eslint src/**/*.ts"
  },
  "dependencies": {
    "commander": "^11.0.0",
    "axios": "^1.6.0",
    "js-yaml": "^4.1.0",
    "keytar": "^7.9.0",
    "winston": "^3.10.0",
    "p-limit": "^5.0.0",
    "cli-progress": "^3.12.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0",
    "tsx": "^4.0.0",
    "jest": "^29.0.0"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

---

## Development Workflow

### Local Development Setup

#### Prerequisites
```bash
# 安装Node.js (版本18.0.0或更高)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# 验证安装
node --version  # 应显示 v20.x.x
npm --version   # 应显示 10.x.x

# 全局安装开发工具
npm install -g typescript tsx jest
```

#### Initial Setup
```bash
# 1. 克隆项目
git clone https://github.com/your-org/polyv-cli-demo.git
cd polyv-cli-demo

# 2. 安装依赖
npm install

# 3. 复制环境变量模板
cp .env.example .env

# 4. 构建项目
npm run build

# 5. 运行测试确保环境正常
npm test

# 6. 全局链接本地开发版本
npm link

# 7. 验证安装
polyv-cli --version
polyv-cli --help
```

#### Development Commands
```bash
# 开发模式 - 直接运行TypeScript
npm run dev -- --help
npm run dev -- config init
npm run dev -- channel list

# 构建项目
npm run build         # 生产构建
npm run build:watch   # 监听模式构建

# 测试相关
npm test              # 运行所有测试
npm run test:unit     # 仅单元测试
npm run test:watch    # 监听模式测试
npm run test:coverage # 测试覆盖率报告

# 代码质量
npm run lint          # 代码检查
npm run lint:fix      # 自动修复代码问题
npm run format        # 代码格式化

# 清理和重置
npm run clean         # 清理构建产物
npm run reset         # 完全重置 (清理 + 重新安装)
```

### Environment Configuration

#### Required Environment Variables

```bash
# 开发环境变量
NODE_ENV=development
LOG_LEVEL=debug
CLI_CONFIG_DIR=~/.polyv-cli-dev
POLYV_API_BASE_URL=https://api.polyv.net/live
POLYV_DEV_API_BASE_URL=https://dev-api.polyv.net/live

# 缓存配置
CACHE_ENABLED=true
CACHE_TTL=300
CACHE_MAX_ENTRIES=1000

# 日志配置
LOG_FILE_PATH=~/.polyv-cli-dev/logs/operations.log
LOG_FILE_MAX_SIZE=10485760  # 10MB
LOG_FILE_MAX_FILES=7        # 保留7天

# API配置
API_TIMEOUT=30000           # 30秒超时
API_RETRY_COUNT=3           # 重试3次
API_RETRY_DELAY=1000        # 重试延迟1秒
MAX_CONCURRENCY=5           # 最大并发数
```

### 开发工作流最佳实践

#### Git工作流
```bash
# 功能开发流程
git checkout develop
git pull origin develop
git checkout -b feature/batch-operations
# 进行开发...
git add .
git commit -m "feat: 添加批量操作功能"
git push origin feature/batch-operations
# 创建Pull Request
```

#### 代码提交规范
```bash
# 提交消息格式: <type>(<scope>): <description>

# 类型说明:
feat      # 新功能
fix       # bug修复  
docs      # 文档更新
style     # 代码格式调整
refactor  # 代码重构
test      # 测试相关
chore     # 构建工具、辅助工具变动

# 示例:
feat(channel): 添加批量创建频道功能
fix(auth): 修复签名生成算法错误
docs(api): 更新API文档说明
test(batch): 添加批量操作单元测试
```

---

## Deployment Architecture

### Deployment Strategy

**Frontend Deployment:**
- **Platform:** npm registry
- **Build Command:** npm run build
- **Output Directory:** dist/
- **CDN/Edge:** npm CDN (jsDelivr, unpkg)

**Backend Deployment:**
- **Platform:** npm registry
- **Build Command:** npm run build
- **Deployment Method:** npm publish

### CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [18, 20]

    steps:
    - uses: actions/checkout@v4
    
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - run: npm ci
    - run: npm run lint
    - run: npm run build
    - run: npm run test:coverage
```

### Environments

| Environment | Frontend URL | Backend URL | Purpose |
|-------------|-------------|-------------|---------|
| Development | local CLI | localhost:3000 | 本地开发 |
| Testing | npm registry (beta) | test API | 预发布测试 |
| Production | npm registry | prod API | 生产环境 |

---

## Security and Performance

### Security Requirements

**Frontend Security:**
- 敏感数据本地加密存储
- 系统密钥库安全访问
- 配置文件权限控制

**Backend Security:**
- API签名认证机制
- 请求参数验证
- 错误信息安全处理

**Authentication Security:**
- 本地密钥库存储
- 签名算法安全实现
- 凭证生命周期管理

### Performance Optimization

**Frontend Performance:**
- CLI响应时间 <2秒
- 批量操作进度反馈
- 本地缓存优化

**Backend Performance:**
- API响应时间 <5秒
- 并发请求控制
- 错误重试机制

---

## Testing Strategy

### Testing Pyramid
```
    E2E Tests
   /        \
Integration Tests
/            \
Unit Tests  Component Tests
```

### Test Organization

#### Unit Tests
```
tests/unit/
├── commands/
├── services/
├── repositories/
├── clients/
└── utils/
```

#### Integration Tests
```
tests/integration/
├── api-integration.test.ts
├── config-integration.test.ts
└── batch-operation.test.ts
```

#### E2E Tests
```
tests/e2e/
├── cli-commands.test.ts
├── batch-operations.test.ts
└── cross-account.test.ts
```

### Test Examples

#### Unit Test Example
```typescript
// tests/unit/services/channel.service.test.ts
describe('ChannelService', () => {
  let channelService: ChannelService;
  let mockApiClient: jest.Mocked<PolyvApiClient>;

  beforeEach(() => {
    mockApiClient = createMockApiClient();
    channelService = new ChannelService(mockApiClient);
  });

  it('should create channel successfully', async () => {
    const channelData = { name: '测试频道', newScene: 'topclass' };
    const expectedResult = { channelId: 123456 };
    
    mockApiClient.createChannel.mockResolvedValue(expectedResult);
    
    const result = await channelService.createChannel('account1', channelData);
    
    expect(result).toEqual(expectedResult);
    expect(mockApiClient.createChannel).toHaveBeenCalledWith('account1', channelData);
  });
});
```

#### E2E Test Example
```typescript
// tests/e2e/cli-commands.test.ts
describe('CLI Commands E2E', () => {
  it('should display help message', async () => {
    const result = await runCLI(['--help']);
    
    expect(result.stdout).toContain('Polyv CLI');
    expect(result.stdout).toContain('Usage:');
    expect(result.exitCode).toBe(0);
  });

  it('should create channel via CLI', async () => {
    const result = await runCLI([
      'channel', 'create',
      '--name', '测试频道',
      '--account', 'test-account'
    ]);
    
    expect(result.stdout).toContain('频道创建成功');
    expect(result.exitCode).toBe(0);
  });
});
```

---

## Coding Standards

### Critical Fullstack Rules
- **Type Safety:** 所有API接口和配置必须有完整的TypeScript类型定义
- **Error Handling:** 所有外部API调用必须包含错误处理和重试逻辑
- **Security First:** 敏感信息必须存储在系统密钥库，不得明文保存
- **Configuration Management:** 所有配置通过统一的ConfigManager访问
- **Logging Compliance:** 关键操作必须记录结构化日志用于审计

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Classes | PascalCase | `ChannelService` |
| Functions | camelCase | `createChannel` |
| Constants | UPPER_SNAKE_CASE | `API_TIMEOUT` |
| Files | kebab-case | `channel.service.ts` |

---

## Error Handling Strategy

### Error Flow
```mermaid
sequenceDiagram
    participant CLI
    participant Service
    participant API
    participant Handler

    CLI->>Service: 执行操作
    Service->>API: API调用
    API-->>Service: 错误响应
    Service->>Handler: 处理错误
    Handler->>Handler: 分类错误类型
    Handler->>CLI: 返回用户友好错误
    CLI->>User: 显示错误和建议
```

### Error Response Format
```typescript
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    timestamp: string;
    requestId: string;
  };
}
```

### Error Handling Implementation
```typescript
class ErrorHandler {
  handleApiError(error: AxiosError): ProcessedError {
    if (error.response?.status === 429) {
      return {
        type: 'RATE_LIMIT',
        message: 'API调用频率超限',
        suggestion: '请稍后重试，或降低并发数量'
      };
    }
    
    if (error.code === 'ECONNRESET') {
      return {
        type: 'NETWORK_ERROR',
        message: '网络连接异常',
        suggestion: '请检查网络连接后重试'
      };
    }
    
    return {
      type: 'UNKNOWN_ERROR',
      message: error.message,
      suggestion: '请查看日志获取更多信息'
    };
  }
}
```

---

## Monitoring and Observability

### Monitoring Stack
- **CLI Operations:** Winston结构化日志
- **API Performance:** 请求时间和错误率统计
- **Error Tracking:** 详细错误日志和分类
- **Usage Analytics:** 命令使用频率统计（可选）

### Key Metrics

**Frontend Metrics:**
- 命令响应时间
- 用户操作错误率
- 批量操作成功率
- 配置错误频率

**Backend Metrics:**
- API请求成功率
- API响应时间
- 重试次数统计
- 并发控制效果

---

这份完整的架构文档为Polyv CLI工具提供了全面的技术指导，涵盖了从高层设计到实现细节的所有方面。开发团队可以基于这个架构进行具体的功能开发和实现。