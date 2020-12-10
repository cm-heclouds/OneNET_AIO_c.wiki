## 1. SDK概述

本SDK主要用于设备侧和平台的数据通信，要求设备侧可访问互联网，支持TCP/IP协议栈（根据不同的接入协议或服务，数据底层可能使用TCP通信或者UDP通信）。如果用户设备需要使用LoRa、Zigbee等不支持TCP/IP协议栈的本地通信方式，建议将用户设备接入本地的数据网关，在网关侧移植SDK/开发接入OneNET平台。

## 2.  SDK基本框架

OneNET平台支持多种设备接入协议，提供如EDP、MQTT、Modbus、HTTP、MQTT物联网套件、NB-IoT物联网套件等，满足多种应用场景的使用需求。为了帮助开发者快速实现设备接入，减少对协议细节的学习成本，我们对最常用的几种协议进行了SDK封装，并进行上层用户接口的统一，帮助用户在一次开发后能近乎无缝切换使用其它接入协议。

SDK设计基于功能分层，基本应用框架如下图所示：

![SDK使用说明_框架](images/userguide_1.png)

其中：

**系统适配层**：主要提供系统平台、芯片相关系统接口封装，包括计时器、网络收发接口、系统资源调用以及部分C库函数接口。SDK移植主要工作在于该功能层接口的实现。

**安全保护层**：主要用于向上层提供安全相关的应用接口，例如TLS接口、DTLS接口、加密芯片等。

**应用协议层**：该功能层目前集成了两个开源应用协议栈，MQTT - PahoMQTT、CoAP - ercoap，并根据各自的协议特点提供一套接口定义，便于后续替换协议栈或直接使用集成了通信协议栈的通信模组。

**通用接入/物模型接入**：作为OneNET接入协议的核心层，主要用于封装OneNET平台各种接入协议数据。其中，通用接入模块适用于对数据有自主处理能力的用户，OneNET只作为数据通道；物模型接入构建了标准化的数据模型，用户需要对实体设备进行数字化，在云端定义该实体的数据模型。

**用户统一接口**：主要针对通用接入方式，根据OneNET平台数据流模型抽象出统一接口。

**物模型自定义功能**：用户在使用物模型接入时，在云端定义实体设备的数据模型后，平台将根据用户配置自动生成对应的功能接口供用户集成使用。

## 3. SDK目录说明

OneNET设备接入统一SDK基本目录结构如下图：

![SDK使用说明_目录结构](images/SDK使用说明_目录结构.png)

|  目录名   | 说明                                                         |
| :-------: | ------------------------------------------------------------ |
|   build   | 主要用于存放编译相关的内容，包括配置界面工具Kconfiglib、Windows平台下的命令行工具msys2、默认配置文件目录configs、编译规则文件rules |
|  common   | 主要包括一些常用的工具或算法接口封装，与系统平台无关         |
| examples  | 主要包括示例代码                                             |
|  onenet   | 主要包含平台接入协议相关代码，其中iot目录包含通用平台接入，tm目录包含物模型接入，utils目录包含一部分通用接口封装 |
| platforms | 主要包含系统适配层的内容，由include目录内的头文件定义适配接口，其它目录（例如图示linux）则包含对应平台的适配实现代码 |
| protocols | 主要包含应用协议层的内容，集成了两个开源协议栈               |
| security  | 主要包含安全相关的接口封装，目前仅TLS接口实现。              |
| services  | 主要包含平台相关服务应用，例如通用OTA                        |
|   tools   | 主要包含一些开源工具或工具类接口封装                         |

## 4. SDK移植说明

### 1. 移植概述

OneNET设备接入统一SDK以C语言源代码的方式提供，本身并不限制用户使用的硬件平台，以及所使用的操作系统平台，S通过系统适配层的接口封装来屏蔽底层差异。

在实际使用中，用户需要自行完成系统适配层接口的实现。目前SDK已提供了基于Linux的实现源码，用户可参考实现。

### 2. 移植前准备

- 云端开发准备

  用户需要在OneNET平台注册帐号，了解OneNET接入相关的产品介绍，熟悉网页控制台的基本操作，并在控制台中根据需求创建对应接入协议的产品及设备实例。

- 本地开发准备

  用户需要在本地准备相应的开发、编译环境（推荐使用Ubuntu进行SDK的基础体验），并通过指定链接获取SDK源代码。

### 3. SDK配置

OneNET设备接入统一SDK使用了一个开源、基于Python的类内核Kconfig的图形化工具：[Kconfiglib](https://github.com/ulfalizer/Kconfiglib)。

#### 1. 配置前准备

使用SDK的配置功能前，您需要准备Python运行环境（要求Python3.2+），并安装curses库:

- Linux（以Ubuntu为例）：

  `sudo apt install python3 libncurses6`

- Windows：进入[Python官网](https://www.python.org/)下载适配您操作系统的安装包，并在python环境下进行安装：

  `pip install windows-curses`

#### 2. 配置概述

SDK的配置功能借助Phthon的跨平台特性实现了Linux、Windows双平台通用。SDK会根据常见的应用场景，内置若干个默认配置文件，用户可选择使用默认配置或自定义，也可以基于默认配置进行修改，满足个性化需求。

使用SDK配置功能需要在SDK顶层目录中运行：

- Linux（以Ubuntu为例）：命令行运行`./config.sh`
- Windows：双击运行`config.cmd`

#### 3. 配置基本操作

运行/点击命令启动配置界面后，用户首先可以看到加载选项，如下图所示：

![SDK使用说明_配置启动选项](images/SDK使用说明_配置启动选项.png)

用户可输入数字选择加载预置的配置文件进行配置或选择进行全自定义配置。

![SDK使用说明_配置界面](images/SDK使用说明_配置界面.png)

配置界面使用方向键的上下键来选择配置项，方向右键/回车键进入子菜单，方向左键/Esc键返回上级菜单。其它操作可参考配置界面下部的按键说明。

#### 4. 配置项说明

- Platforms（平台相关）

  - Target Platform（编译目标平台类型）

    目前固定为**Linux**。

  - Target Platform Arch（编译目标平台架构类型）

    主要用于适配部分数据类型位宽，可选**32Bit**（32位架构）、**64Bit**（64位架构）。

- Common（通用配置）

  - Enable Debug Log（启用调试日志）

    - Debug Log Output Level（调试日志输出等级）

      设定调试日志输出等级，当日志等级低于设定等级时才能输出。可设定等级包括**INFO**（信息）、**DEBUG**（调试）、**WARNING**（警告）、**ERROR**（错误）。

    - Debug Log Buffer Length（调试日志缓存数据长度）

      设定输出日志的最长长度，可适当减小以节省内存开销。

- Access Setting（平台接入设置）
  
- Access Method（平台接入方法）
  
  可选**PaaS Common**（通用接入）和**Things Model**（物模型接入）。当选择不同的接入方法时，后续需要配置的选项可能不同。
  
- Access Protocol（平台接入协议）
  
    当**Access Method**选择为**PaaS Common**时，可选**EDP**（EDP协议）、**MQTT**（MQTT协议）、**MQTTs**（MQTT物联网套件）、**NB-IoT**（NB-IoT物联网套件）；
  
    当**Access Method**选择为**Things Model**时，可选**MQTT**（TM-MQTT）、**CoAP**（TM-CoAP）。
  
  - EDP Notify With Ack（EDP协议上报是否需要响应）
  
    选项仅当**Access Method**选择为**PaaS Common**，**Access Protocol**选择为**EDP**时可见。
  
  - Access Token Signature Method（接入令牌的签名算法）
  
    选项仅当**Access Method**选择为**PaaS Common**，**Access Protocol**选择为**MQTTs**或**Access Method**选择为**Things Model**时可见，可选MD5、SHA1、SH256。
  
  - **Objects Max Count**（用户数据实例最大数量）和**Resource Max Count Per Object**（每个数据实例的最大资源数）
  
    选项仅当**Access Method**选择为**PaaS Common**，**Access Protocol**选择为**NB-IoT**时可见，用户可根据实际应用设置适当的值，节省内存开销。
  
  - ThingsModel Protocol  Ver.（物模型协议版本）
  
    选项仅当**Access Method**选择为**Things Model**时可见，必须为默认值1.0
  
  - Reply Timeout(In ms)（数据包响应超时时间）
  
    选项仅当**Access Method**选择为**Things Model**时可见，用于设置设备上行数据后，判定平台响应包超时的时间。
  
  - Life Time（心跳间隔）
  
    选项仅当**Access Method**选择为**Things Model**时可见，用于配置设备心跳包超时间隔。当设备与平台的无数据交互时间超过该配置，平台将判定设备离线。
  
  - Buffer Setting（缓冲区设置）
  
    该选项用于设置SDK所需的缓冲区长度，适当减小可以节省内存开销。
  
    - Payload Length（负载数据长度）
    - Send Buffser Length（网络数据发送缓冲区长度）
    - Receive Buffer Length（网络数据接收缓冲区长度）
  
- Security（安全配置）

  - Network with TLS（开启网络TLS功能）

    选项仅当**Access Method**选择为**PaaS Common**，**Access Protocol**选择为**MQTTs**或**Access Method**选择为**Things Model**，**Access Protocol**选择为**MQTT**时可见。

    - TLS Library（TLS功能库选择）

      目前固定为WolfSSL。

- Build Options（编译选项）

  配置SDK编译选项，仅作用于Linux环境下的SDK编译。

  - Build Example（是否编译示例程序）

    编译系统将根据配置的接入协议编译对应的示例代码，并在当前目录生成名为onenet_aio的可执行程序。

  - Cross Compiler（设置交叉编译工具）

    默认为空。

  - C FLAGS（设置代码编译选项）

    以列表方式配置编译选项，例如`-g -Wall`等。

  - LD FLAGS（设置目标文件链接选项）

    以列表方式配置链接选项。

  - Link Libs（设置编译示例程序时需要链接的第三方库）

    以列表方式配置需要链接的第三方库，例如`-lpthread -lm`等。

### 4. SDK代码导出（可选）

用户对SDK进行配置后，可选择将已配置功能相关的代码导出，无需使用全量SDK代码，方便用户使用其它IDE进行开发集成。

使用SDK代码导出功能需要在SDK顶层目录中运行：

- Linux（以Ubuntu为例）：命令行运行`./export.sh`
- Windows：双击运行`export.cmd`

### 5. SDK编译（可选）

SDK默认使用Makefile方式进行编译，用户配置相关功能后，直接在SDK顶层目录运行`make`即可。

### 6. 系统适配接口移植说明

#### 1. 系统调用/库函数接口

- 内存操作函数

  |    接口     |                  说明                  |
  | :---------: | :------------------------------------: |
  | osl_malloc  |              动态分配内存              |
  |  osl_free   |           释放动态分配的内存           |
  | osl_memcpy  |                内存拷贝                |
  | osl_memmove | 内存拷贝，支持目标区域和源区域存在重叠 |
  | osl_memset  |               内存初始化               |

- 字符串处理函数

  |          接口          |                     说明                     |
  | :--------------------: | :------------------------------------------: |
  | osl_strdup/osl_strndup | 拷贝字符串到新的地址，不使用后需osl_free释放 |
  |       osl_strcpy       |                  拷贝字符串                  |
  |       osl_strlen       |                计算字符串长度                |
  |       osl_strcat       |                  连接字符串                  |
  | osl_strcmp/osl_strncmp |                  比较字符串                  |
  |       osl_strstr       |                  查找字符串                  |
  |      osl_sprintf       |                 格式化字符串                 |
  |       osl_sscanf       |                  解析字符串                  |

- 其它

  |      接口      |    说明    |
  | :------------: | :--------: |
  | osl_get_random | 获取随机数 |

#### 2. 时间相关接口

- 时间函数

  |           接口           |          说明           |
  | :----------------------: | :---------------------: |
  | time_count_ms/time_count | 返回时间计数（毫秒/秒） |
  | time_delay_ms/time_delay | 以毫秒/秒级进行休眠延迟 |

- 计时器接口

  |         接口         |           说明           |
  | :------------------: | :----------------------: |
  |   countdown_start    |      启动一个计时器      |
  |    countdown_set     | 重新设置计时器的到期时间 |
  |    countdown_left    | 返回计时器到期的剩余时间 |
  | countdown_is_expired |   判断计时器是否已到期   |
  |    countdown_stop    |      销毁指定计时器      |

#### 3. 网络通信接口-TCP

TCP接口主要用于EDP、MQTT相关的接入方式，NB、CoAP等方式无需移植。

|      接口      |            说明             |
| :------------: | :-------------------------: |
|  tcp_connect   |      连接指定网络地址       |
|    tcp_send    | 通过已建立的TCP连接发送数据 |
|    tcp_recv    | 通过已建立的TCP连接接收数据 |
| tcp_disconnect |     断开已建立的TCP连接     |

#### 4. 网络通信接口-UDP

UDP接口主要用于物模型接入的CoAP方式，其它接入方式无需移植。

|      接口      |                    说明                     |
| :------------: | :-----------------------------------------: |
|  udp_connect   |  建立一个UDP句柄，并设置默认的远端收发地址  |
|    udp_bind    |            绑定UDP句柄的本地端口            |
|    udp_send    | 通过已建立的UDP句柄发送数据到默认的远端地址 |
|   udp_sendto   | 通过已建立的UDP句柄发送数据到指定的远端地址 |
|    udp_recv    |         通过已建立的UDP句柄接收数据         |
|  udp_recvfrom  |  通过已建立的UDP句柄接收来自指定地址的数据  |
| udp_disconnect |             销毁已建立的UDP句柄             |


### 7. 用户接口应用说明

#### 1. 通用接入

通用接入方式需要使用onenet/iot/iot_api.h中所定义的接口，主要包括以下内容：

1. 打开设备

   - 函数原型

     ```c
     enum iot_proto_e
     {
         IOT_PROTO_EDP = 0, // EDP方式接入
         IOT_PROTO_MQTT，   // MQTT方式接入
         IOT_PROTO_MQTTS，  // MQTT物联网套件方式接入
         IOT_PROTO_NBIOT    //NB-IoT物联网套件方式接入
     };
     union network_cert_u
     {
         /** TLS证书缓冲区地址，CA证书形式*/
         const int8_t *ca_cert;
         /** DTLS鉴权用PSK缓冲区地址*/
         const int8_t *psk;
     };
     struct network_param_t
     {
         /** 服务器地址，为空时使用内部默认地址*/
         const int8_t *remote_addr;
         uint16_t remote_port;
         uint16_t cert_len;
         union network_cert_u cert_buf;
     };
     struct iot_cloud_config_t
     {
         /** 服务器网络连接参数，设置为空时使用协议内置的默认服务器配置*/
         struct network_param_t *server_param;
         /** OneNET平台创建的产品ID*/
         int8_t *product_id;
         /** 设备唯一识别码，产品内唯一。建议使用IMEI*/
         int8_t *device_sn;
         /** 认证信息*/
         int8_t *auth_code;
         /** 设备保活时间*/
         int8_t life_time;
     };
     typedef int32_t (*iot_dev_event_cb)(enum iot_dev_event_e /*event*/, void * /*data*/, uint32_t /*data_len*/);
     void *iot_dev_open(enum iot_proto_e proto, struct iot_cloud_config_t *cloud, iot_dev_event_cb event_handle, uint32_t timeou_ms);
     ```

   - 功能说明

     本接口主要用于配置设备接入平台所使用的接入协议以及接入平台所需的身份信息并连接平台，同时还向SDK注册了一个回调函数，用于通知用户诸如连接平台、断开平台、收到下发数据等事件。

2. 关闭设备

   - 函数原型

     ```c
     int32_t iot_dev_close(void *dev, uint32_t timeout_ms);
     ```

     其中，传入参数`dev`为用户调用`iot_dev_open`所返回的设备实例。

   - 功能说明

     本接口主要用于断开设备与平台的连接。

3. 设备处理主循环

   - 函数原型

     ```c
     int32_t iot_dev_step(void *dev, uint32_t timeout_ms);
     ```

     其中，传入参数`dev`为用户调用`iot_dev_open`所返回的设备实例。

   - 功能说明

     本接口为数据下行处理的主循环，负责接收并解析所有下行数据，并根据数据解析内容调用已注册的回调函数通知用户。

4. 推送原始数据

   - 函数原型

     ```c
     int32_t iot_dev_push_rawdata(void *dev, const int8_t *resource, void *raw_data, uint32_t data_len, uint32_t timeout_ms);
     ```

     其中：

     `dev`：用户调用`iot_dev_open`所返回的设备实例。

     `resource`：需要推送的目标资源标识，可以是目标设备ID（EDP接入），也可以是自定义主题（MQTT/MQTTs接入）。当设置为空时，则直接上传到OneNET进行保存，与`iot_dev_notify`用途一致。

     `raw_data`：需要推送的原始数据缓冲区地址。

     `data_len`：需要推送的原始数据长度。

   - 功能说明

     本接口主要用于一些支持设备间通信的接入协议，如EDP、MQTT、MQTTs方式。

5. 上报数据到OneNET

   - 函数原型

     ```c
     enum iot_data_type_e
     {
         IOT_DATA_TYPE_INT = 0, /**<整型数据，长度8字节 */
         IOT_DATA_TYPE_FLOAT,   /**<单精度浮点型数据 */
         IOT_DATA_TYPE_STRING,  /**<字符串型数据 */
         IOT_DATA_TYPE_BINARY,  /**<二进制数据 */
         IOT_DATA_TYPE_DUMMY = 0xFFFFFFFF
     };
     union iot_data_buf_u
     {
         /** 数据为int型时使用*/
         int64_t val_int;
         /** 数据为float型时使用*/
         float64_t val_float;
         /** 数据为string型时使用*/
         int8_t *val_str;
         /** 数据为binary型时使用*/
         struct
         {
             uint32_t buf_len;
             int8_t *buf;
         } val_bin;
     };
     struct iot_data_t
     {
         /** 数据标识，对应OneNET数据流或资源定义。*/
         const int8_t *data_id;
         /** 数据时间戳，UNIX标准时间戳格式。上传时为空则平台自动以收到数据的时间为时间戳*/
         uint32_t timestamp;
         /** 数据类型*/
         enum iot_data_type_e data_type;
         /** 数据缓冲区*/
         union iot_data_buf_u buf;
     };
     int32_t iot_dev_notify(void *dev, struct iot_data_t *data, uint32_t timeout_ms);
     ```

   - 功能说明

     本接口主要用于上报数据保存到OneNET平台。数据基于平台的数据流模型，其中data->data_id对应到平台的数据流名称，用户需要根据实际情况传入参数。

6. 订阅资源

   - 函数原型

     ```c
     int32_t iot_dev_observe(void *dev, const int8_t *resource, uint32_t timeout_ms);
     ```

   - 功能说明

     本接口主要用于NB-IoT物联网套件（订阅的目标资源为objID_instID_resID的数据流标识）及MQTT/MQTTs接入（订阅的目标资源为消息主题：topic）方式，当资源订阅后，当资源存在新的数据，平台将会把数据下发到设备。

7. 取消已订阅的资源

   - 函数原型

     ```c
     int32_t iot_dev_observe_cancel(void *dev, const int8_t *resource);
     ```

   - 功能说明

     取消已订阅的资源。

#### 2. 物模型接入

物模型接入由两部分构成：用户抽象的设备功能接口+通用功能接口构成。

1. 设备功能接口

   物模型接入方式要求用户对自己的产品进行数字化抽象并建立物模型，使用三种基础功能（属性、服务、事件）来描述设备能做什么，能对外提供什么服务。

   用户在云端定义设备物模型后，可直接在页面导出该物模型对应的设备功能接口（tm_user）。功能接口将根据三种基础功能的分类来向用户提供接口：

   - 属性

     - 上报属性

       ```c
       int32_t tm_prop_XXX_notify(void *data, prop_type, uint64_t timestamp, uint32_t timeout_ms)
       ```

       其中：

       `XXX`为用户在平台为该属性定义的标识符名称；

       `prop_type`将根据该属性的实际数据类型生成不同的定义；

       `timestamp`用于描述该属性数据的时间戳，单位ms；

       `timeout_ms`用于指定上报该属性的超时时间，单位ms。

     - 读取属性

       ```c
       int32_t tm_prop_XXX_rd_cb(void *data);
       ```

       当属性具备读取的功能时，平台将为其自动生成一个读取回调函数。函数将由SDK在接收到属性读取请求时自动调用，函数内部则会根据XXX属性的实际数据类型生成模板，帮助用户将该属性的值写入data，并将数据回复到平台。

     - 设置属性

       ```c
       int32_t tm_prop_XXX_wr_cb(void *data);
       ```

       当属性具备设置的功能时，平台将为其自动生成一个设置回调函数。函数将由SDK在接收到属性设置请求时自动调用，函数内部则会根据XXX属性的实际数据类型从data中提取需要设置的属性值，用户需要利用该属性值使设备生效。

   - 事件

     事件只具备上报属性，不支持平台侧进行读取或设置。

     事件上报接口定义与属性上报接口定义一致。

   - 服务

     服务只具备由云端调用的功能，不会在设备侧主动触发。

     ```c
     int32_t tm_svc_XXX_cb(void *in_data, void *out_data);
     ```

     用户在平台创建服务功能后，平台将生成一个服务调用回调函数，并在其中根据服务输入输出属性定义提供模板来将数据从in_data中解析出来，并将经过服务处理过的数据打包进out_data中。

2. 通用功能接口

   物模型接入通用功能接口位于onenet/tm/tm_api.h中，主要提供一些初始化相关的接口，并提供一些数据通道接口/回调来与设备功能接口进行交互。用户在实现业务的过程中，除了需要使用从平台定义并下载的设备功能接口以外，还需要调用以下接口：

   - 物模型初始化

     本接口主要用于设定平台为属性、服务自动生成的回调函数列表，该列表定义位于tm_user.c中。

   - 物模型接入登录

     ```c
    int32_t tm_login(const int8_t *product_id, const int8_t *dev_name, const int8_t *access_key, uint32_t timeout_ms);
     ```

     其中，产品ID（product_id），接入密钥（access_key）均可以在平台产品控制台中查看；

     设备名称（dev_name）由用户定义，并需要在平台产品控制台使用该名称创建设备。
   
   - 物模型接入登出
   
     ```c
     int32_t tm_logout(uint32_t timeout_ms);
     ```
   
   - 物模型接入处理主循环
   
     ```c
     int32_t tm_step(uint32_t timeout_ms);
     ```
   
   - 物模型接入获取期望属性值（可选）
   
     ```c
     int32_t tm_get_desired_props(uint32_t timeout_ms);
     ```
   
     用户调用该接口后，SDK将把平台下发的期望属性值通过属性设置的回调函数通知到用户。
   
   - 物模型接入删除期望属性值（可选）
   
     ```c
     int32_t tm_delete_desired_props(uint32_t timeout_ms);
     ```
   
     