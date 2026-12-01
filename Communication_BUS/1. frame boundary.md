这次直接用清晰的 Markdown 和代码写清楚，不再全塞进 Mermaid。

  

### 一、帧界定的常见方式

在字节流或总线上，帧界定（Framing）的作用是告诉收端：“一帧从哪开始、到哪结束”。常见有四类：

  

1. **特殊界定符 + 转义填充（Byte Stuffing / Escape）**
    
    - 例如用 `0x7E` 作为帧起止标志（FLAG），用 `0x7D` 作为转义符（ESC）。
        
    - 适合异步串口、自定义字节流协议，优点是不依赖固定帧长或精确空闲时间；缺点是数据里若出现特殊字节会增加发送长度，且帧长不固定。
        
2. **帧头 + 长度字段（Length-Prefixed）**
    
    - 典型结构：`SOF(1~2B) + LEN(1~2B) + PAYLOAD + CRC(1~2B)`。
        
    - 收端先匹配帧头，再读出 `LEN`，按长度收够字节后校验 CRC。工业控制和总线协议里最常见，但一旦 `LEN` 发生位错，后续切分可能错位，因此必须配合帧头校验和 CRC。
        
3. **空闲时间 / 帧间隔界定（Idle / Inter-frame Gap）**
    
    - 总线静默超过设定时间（如 `>= 3.5` 个字符时间或 `2ms`）认为上一帧结束。常见于 RS-485 / Modbus RTU。缺点是受操作系统调度或中断延迟影响时，容易把一帧拆成两帧或把两帧粘在一起。
        
4. **硬件电平/时钟界定**
    
    - 如 SPI 的 `CS` 片选拉低开始、拉高结束；或专用同步总线的帧同步信号。最省软件解析开销，但需要额外硬件信号线。
        

### 二、转义字符是如何区分“界定符”和“相同 Payload 字节”的？

核心原理只有一句话：**用“转义前缀 + 掩码变换”把线缆上的字节流拆成“控制语义”和“纯数据语义”，接收端靠一个状态位（`in_esc`）来决定当前字节是“控制指令”还是“被还原的数据”。**

  

假设约定：

  

- 帧边界标志 `FLAG = 0x7E`
    
- 转义字符 `ESC = 0x7D`
    
- 变换掩码 `MASK = 0x20`（异或运算满足 `a ^ MASK ^ MASK == a`，可逆且简单）
    

#### 发送端怎么编码？

遍历原始 `payload` 的每个字节 `b`：

  

- 如果 `b == FLAG (0x7E)`：线缆上不能直接发 `0x7E`（否则收端会以为帧结束了），而是先发一个 `ESC (0x7D)`，再发 `0x7E ^ 0x20 = 0x5E`。
    
- 如果 `b == ESC (0x7D)`：线缆上也不能直接发 `0x7D`（否则收端会以为后面跟的是转义数据），而是先发一个 `ESC (0x7D)`，再发 `0x7D ^ 0x20 = 0x5D`。
    
- 如果是其他普通字节（比如 `0x11`）：直接发 `0x11`。
    

#### 接收端怎么区分？

接收端维护一个布尔状态 `in_esc`（初始为 `false`）：

  

- **当 `in_esc == false` 时**：
    
    - 收到 `0x7E`：这是**真正的帧边界**（一帧开始或一帧结束）。
        
    - 收到 `0x7D`：这是**真正的转义前缀**，**不写入 payload 缓冲**，只把 `in_esc` 置为 `true`。
        
    - 收到其他字节：直接作为普通 payload 写入缓冲。
        
- **当 `in_esc == true` 时**：
    
    - 紧跟在 `0x7D` 后面的这个字节，**一律按“被转义的数据”处理**，不再判断它是不是 `0x7E` 或 `0x7D`。
        
    - 计算 `b ^ 0x20` 还原出原始字节存入 payload，然后把 `in_esc` 清回 `false`。
        

这样，线缆上即使出现 `7D 5E`，收端看到 `7D` 时置 `in_esc = 1`，看到 `5E` 时执行 `5E ^ 20 = 7E` 并清零，**既还原出了原始 Payload 中的 `0x7E`，又没有误触发帧结束**。

### 三、C 语言转义编解码 Demo

C

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

#define FRAME_FLAG 0x7E
#define FRAME_ESC  0x7D
#define ESC_MASK   0x20

/* 发送端：将原始 payload 编码为 [FLAG] + [转义后 payload] + [FLAG] */
size_t frame_encode(const uint8_t *in, size_t in_len, uint8_t *out, size_t out_cap) {
    size_t pos = 0;
    if (out == NULL || out_cap < 2) {
        return 0;
    }

    out[pos++] = FRAME_FLAG;
    for (size_t i = 0; i < in_len; i++) {
        uint8_t b = in[i];
        if (b == FRAME_FLAG || b == FRAME_ESC) {
            if (pos + 2 > out_cap) {
                return 0; /* 输出缓冲区不足 */
            }
            out[pos++] = FRAME_ESC;
            out[pos++] = (uint8_t)(b ^ ESC_MASK);
        } else {
            if (pos + 1 > out_cap) {
                return 0;
            }
            out[pos++] = b;
        }
    }

    if (pos + 1 > out_cap) {
        return 0;
    }
    out[pos++] = FRAME_FLAG;
    return pos;
}

typedef struct {
    uint8_t *buf;
    size_t cap;
    size_t len;
    bool in_frame;
    bool in_esc;
} frame_parser_t;

void frame_parser_init(frame_parser_t *p, uint8_t *buf, size_t cap) {
    p->buf = buf;
    p->cap = cap;
    p->len = 0;
    p->in_frame = false;
    p->in_esc = false;
}

/* 返回值：1=收到完整一帧，0=继续接收，-1=帧格式异常或缓冲区溢出 */
int frame_parser_feed(frame_parser_t *p, uint8_t b, size_t *out_len) {
    if (b == FRAME_FLAG) {
        if (!p->in_frame) {
            /* 帧起始 */
            p->in_frame = true;
            p->in_esc = false;
            p->len = 0;
            return 0;
        } else {
            /* 帧结束前若仍处于转义态，说明缺少被转义字节，属于非法帧 */
            if (p->in_esc) {
                p->in_frame = false;
                p->in_esc = false;
                p->len = 0;
                return -1;
            }
            if (out_len != NULL) {
                *out_len = p->len;
            }
            p->in_frame = false;
            p->in_esc = false;
            p->len = 0;
            return 1;
        }
    }

    if (!p->in_frame) {
        /* 帧外字节直接丢弃，等待下一个 FRAME_FLAG */
        return 0;
    }

    if (p->in_esc) {
        if (p->len >= p->cap) {
            p->in_frame = false;
            p->in_esc = false;
            p->len = 0;
            return -1;
        }
        p->buf[p->len++] = (uint8_t)(b ^ ESC_MASK);
        p->in_esc = false;
        return 0;
    }

    if (b == FRAME_ESC) {
        p->in_esc = true;
        return 0;
    }

    if (p->len >= p->cap) {
        p->in_frame = false;
        p->in_esc = false;
        p->len = 0;
        return -1;
    }

    p->buf[p->len++] = b;
    return 0;
}

int main(void) {
    /* 原始 payload 中特意包含界定符 0x7E 和转义符 0x7D */
    const uint8_t raw_payload[] = {0x01, 0x7E, 0x23, 0x7D, 0x04};
    uint8_t wire[32] = {0};
    uint8_t decoded[32] = {0};
    size_t decoded_len = 0;

    size_t wire_len = frame_encode(raw_payload, sizeof(raw_payload), wire, sizeof(wire));
    printf("Wire bytes (%zu): ", wire_len);
    for (size_t i = 0; i < wire_len; i++) {
        printf("%02X ", wire[i]);
    }
    printf("\n");

    frame_parser_t parser;
    frame_parser_init(&parser, decoded, sizeof(decoded));

    for (size_t i = 0; i < wire_len; i++) {
        int rc = frame_parser_feed(&parser, wire[i], &decoded_len);
        if (rc == 1) {
            printf("Decoded payload (%zu): ", decoded_len);
            for (size_t j = 0; j < decoded_len; j++) {
                printf("%02X ", decoded[j]);
            }
            printf("\n");
        } else if (rc < 0) {
            printf("Frame error at byte %zu\n", i);
        }
    }
    return 0;
}
```

### 四、综合笔记

Markdown


# 底层链路帧界定与转义机制笔记

## 1. 核心结论
- 链路层提取 Payload 的前提是**帧界定（起止边界）**、**帧格式（字段切分规则）**与**校验机制（CRC/Checksum）**协同设计。
- 帧界定解决“一帧从哪开始、到哪结束”；帧格式解决“头、长度、载荷、校验各自占哪几位”；校验解决“边界和载荷是否被干扰破坏”。

## 2. 转义字符（Byte Stuffing）区分原理
- 问题：当 Payload 内部出现与帧界定符（如 `0x7E`）或转义符（如 `0x7D`）相同的字节时，直接发送会导致边界误判或状态错乱。
- 机制：发送端遇到 `FLAG` 或 `ESC` 时，先输出 `ESC`，再输出变换后的字节（如 `b ^ 0x20`）；接收端用 `in_esc` 状态标志区分：
  - `in_esc == false`：遇到 `FLAG` 视作帧边界，遇到 `ESC` 置位 `in_esc = true` 且不写入 Payload，其余字节直接写入。
  - `in_esc == true`：下一字节无条件作为转义后的数据还原（`b ^ 0x20`）写入 Payload，随后 `in_esc` 复位为 `false`。

## 3. 工程避坑点
1. **缓冲区上限保护**：转义会使帧长变长（最坏情况 Payload 全部需要转义，长度接近翻倍），收发缓冲区必须做容量检查，防止溢出。
2. **半帧/丢帧恢复**：若传输中丢了 `FLAG` 或 `ESC`，状态机可能卡在 `in_frame` 或 `in_esc`；工程上应配合接收超时复位、最大帧长截断以及 CRC 校验失败丢弃整帧。
3. **转义与校验的先后顺序**：通常先对原始帧（或 `Header + Payload + CRC`）做字节填充转义后再上总线；接收端先做去转义还原，再对还原出的帧做 CRC 校验。
