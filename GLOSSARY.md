# PhoneMate

PhoneMate helps nontechnical people use their phones, live well, earn through work, and grow through learning, with evidence and explicitly authorized actions. 本词表登记产品概念的正式英文名称与定义；中文作说明。文档版本v0.3.0，公开整理日2026-12-15。定义不表示对应功能已经实现；场景与决定状态见[当前基线](requirements/scenario-needs-function-v0.3.0.md)。

**PhoneMate**:
The user entry point for ontology-based capabilities that help people use their phones, live well, earn through work, and grow through learning, in collaboration with existing applications and devices. 完整北极星：在AI时代，让智能体帮我用好手机、过好生活，在工作中赚到钱，在学习中获得成长。原核心句保留，后三项同属北极星；收益与成长为用户价值目标。入口、场景本体和可执行能力包相互配合；底层部署由既有组件设计另行规定。

## Purpose and scenarios

**Purpose Alignment（用途对齐）**:
A core acceptance principle that resource activity can be related to a purpose approved by the user. 资源活动与用户认可用途的关联须有证据；未知不等于恶意。

**Human-Centered Service（以人为中心的服务；产品哲学）**:
Devices, models, and agents serve a person's goals and well-being through authorized sensing, learning, and action. 手机、电脑、平板、大模型及已有摄像头、录音器和其他传感器围绕人协作，感知当前情境、学习个人习惯并在授权内主动提供服务。英文名是对已明确产品哲学的规范化整理；不要求配齐全部设备，也不表示已经实现或取得实际采集、设置和通信权限。

**Work（工作）**:
A top-level capability scenario covering the user's work activities. 与Learning、Life并列，可进一步分解。

**Learning（学习）**:
A top-level capability scenario covering the user's learning activities. 与Work、Life并列，可进一步分解。

**Life（生活）**:
A top-level capability scenario covering the user's personal-life activities, including physical and mental health. 与Work、Learning并列，具体健康任务另行定义。

**Ontology（本体）**:
A connected semantic model of identifiable things, their properties and relationships, and the authorized actions that support user decisions across scenarios. 此处特指软件系统中说明对象是什么、如何关联、谁能采取什么动作；PhoneMate连接工作/生活/学习等场景本体，围绕同一个人的稳定身份关联角色、目标、偏好、有时间范围的状态、场景、设备、授权和结果。同一人跨场景保持同一身份；观察与状态推断可区分，场景不等于人的身份，每种状态也不必单独成为对象。同一身份关联不自动共享数据和权限，具体模型另议。

**Data Sovereignty（数据主权）**:
The user's authority over how their data is accessed, used, disclosed, corrected, withdrawn and exported within applicable legal and technical constraints. 产品语境指用户可理解并决定数据用途与授权范围；第三方已收数据的完全撤回、任意App可审计等不能无依据承诺。

## Capability execution

**Evolvable and Maintainable Capabilities（可进化、可维护的能力；产品哲学）**:
Capabilities within a Capability Package can evolve and be maintained throughout their lifecycle. 能力可随场景、用户需要及外部条件变化而持续改进，也可在使用中检查、修正问题和维护适用性。这是能力的生命周期原则，不是新增本体对象；可进化与可维护并非同义，前者关注能力如何适应变化，后者关注能力如何持续得到检查、修正和支持。

**Skill（技能）**:
A reusable set of task instructions that guides an agent in performing a defined kind of work. 本项目语境指Agent可复用的任务方法与指令，可引用工具或执行器；与其协作完成能力，不等同于完整能力包。

**Executor（执行器）**:
A component that carries out predefined operations on supplied inputs within an applicable execution contract. 本轮“固定执行器”指执行预先定义操作的组件；执行完成与结论是否成立分别核对，不据“固定”推定输入或结果必然正确。

## Capability and personal information

**Capability Package（能力包）**:
A versioned, subscribable unit of task instructions, tool contracts, execution policies, and validation or review records that enables information intake, understanding, decision-making, and communication or action in a scenario. 与相应场景Ontology关联，并与传统软件协作；不预设本体与能力包严格一对一。其中能力遵循Evolvable and Maintainable Capabilities产品哲学。基础能力可复用，场景数据及授权分开，个人记忆独立于分发包。

**Automation Rule（自动化规则）**:
A specification of actions to take when defined triggers and applicability conditions are satisfied. 可作为Capability Package的内容交付；家庭启用配置、设备绑定及执行授权分别管理，运行与适用性需核对。

**Personal Memory（个人记忆）**:
Persistent user-context information kept separate from capability packages, with distinguishable source records, user statements, agent inferences, and user confirmations. 可承载在授权范围内从使用反馈及感知信息学习的个人习惯与偏好；短时状态不直接变成永久习惯，个人学习与可复用能力包的进化分别管理。用户可查看、纠正、撤回及导出；信息来源和确认状态不等于客观事实证明，学习不自动扩大授权，个人信息不随能力包分发。
_Avoid_: treating a capability package as the user's memory store

**Task Grant（任务授权）**:
A user-approved scope allowing an agent to complete specified task steps within defined limits. 范围扩大时交回用户决定，可查看、修改与撤回。

## Commerce

**Intentcasting（意图广播）**:
A buyer-controlled expression of demand to potential suppliers within an approved disclosure scope. 可以定向、受限匹配或公开表达；表达需求不自动构成购买承诺。

**Matching（撮合）**:
The identification and connection of potentially compatible demand and supply. 连接可能适合的买卖双方；形成匹配不自动表示已经成交。

**Agentic Commerce Platform（智能体商务平台）**:
A separate product supporting agent-mediated trade, including matching demand with supply. 与PhoneMate的购买方及经营者能力包分开；具体契约、履约保障及平台责任另行定义。

## Participants and components

**Role（角色）**:
A context-specific capacity in which a person participates in an activity and is associated with relevant capabilities. 同一个人在不同任务中可承担购买者、经营者、家庭成员等角色；角色关联能力，不自动授予数据或动作权限，具体角色目录另议。

**Personal Agent（个人专属智能体）**:
An agent dedicated to a person, supporting their purposes and collaborating with other agents within applicable permissions. 家庭场景覆盖成人和孩子；互联不自动共享私人信息或取得设备控制权，适龄使用及监护规则另行设计。专属关系不要求独立硬件或进程。

**User（用户）**:
The nontechnical person whose purposes, device configuration decisions, information, and authorizations PhoneMate serves. 包含普通人及企业管理者，从首批用户开始。
_Avoid_: assuming a programmer or Coding Agent user as the default customer

**FDE（Forward Deployed Engineer，前线部署工程师）**:
A trained service practitioner who helps customers configure, learn, and operate capabilities under a visible, scoped, time-limited, revocable and audited service authorization. FDE服务权限与Agent任务授权分别管理。

**Desktop Agent（电脑端Agent）**:
The computer-hosted PhoneMate agent coordinating user purposes, tasks, evidence, and authorized actions. 电脑同时可为被管理设备。

**Mobile Companion（手机协作端）**:
The optional phone component providing supported device capabilities and a user interaction and handover entry. 手机与电脑可查看同一任务状态，执行取决于设备能力和授权。

**Gateway Extension（出口插件）**:
The optional network-device component observing or controlling traffic within an explicitly defined scope. 不因安装而覆盖所有设备流量，也不直接控制手机本地文件读取。
