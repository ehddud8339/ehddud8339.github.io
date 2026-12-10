---
layout: post
title: "[TCAD'25] FlexHMB: A Flexible HMB Design Toward\r

  Bufferless Mobile Flash"
date: 2026-12-09
categories:
  - 논문 리뷰
tags:
  - HMB
  - DRAM-less
  - Mobile
  - Flash
---
본 논문은 모바일 환경에서 DRAM-less SSD(논문에선 *Mobile Flash*)를 사용할 때의 성능 제약을 HMB를 활용하여 해결한다. 

주요 문제로 DRAM이 없으므로 write buffer(WR)로 **SLC(Single Level Cell) buffer**를 사용하여
1. 지속적으로 좋은 성능을 제공하지 못하며,
2. 비효율적인 flash 용량 활용과
3. flash 수명을 마모시키는 문제를 제기한다.

이를 해결하기 위해 저자들은 **FlexHMB**를 제안하며 아래의 세 가지 문제를 해결하고자 한다.
1. SLC WR을 HMB로 완전히 대체하여 문제 2, 3을 차단한다.
2. HMB의 휘발성을 해결하기 위해 **wrtie transaction**을 도입한다.
3. 메모리를 효율적으로 활용하기 위해 **dynamic resizing** 기법을 사용한다.

## 1. Background & Motivation

모바일 환경에서 작은 하드웨어, 생산 단가, 전력 문제로 인해 DRAM-less인 Mobile flash의 사용이 증가한다. 이때, Mobile flash는 write 성능을 향상 시키기 위해 기존 TLC 중 일부를 **SLC WR**로 활용한다.

하지만, SLC WR은 여전히 **DRAM 보다 느리며**, **flash의 용량과 수명**을 크게 줄인다.
- 전체 용량 중 10%를 SLC WR로 활용하게 되면 20%의 용량 손실이 발생한다.
	- TLC는 cell 당 3bit, SLC는 cell 당 1bit만 저장하여 2/3은 활용할 수 없게 되는 것.
- 심지어 SLC WR에서 영구 저장을 위해 TLC로 이동하는 **reclamation**은 I/O 지연을 크게 증가시킨다.

![Fig. 2](../assets/img/posts/2026-12-09/fig2.png)

논문의 Fig 2.는 8GB 메모리를 가지는 모바일 환경에서 data-intensive 앱을 실행 시켰을 때, write 양과 사용하는 메모리를 보여준다.

앱의 write 패턴은 가끔 burst write를 제출하고, 그 외에는 아주 작은 양만 쓴다. 또한, 최대 traffic도 420MB로 WB 크기로 생각 중인 512MB 보다 적으며, 메모리 사용량도 여유가 있다.

즉, 메모리가 부족한 모바일 환경에서도 HMB를 WB로 활용할 수 있다는 걸 보여준다.

HMB는 결국 휘발성 메모리이므로 **consistency**를 보장해야 하는데, 저자들은 모바일 환경이 매우 엄격하게 영속성을 보장하지 않아도 되며, **Order consistency** 정도만 지켜주면 된다고 주장한다.
- 동일한 파일에 대해 새로운 데이터가 영속화되기 전, 이전에 제출된 데이터가 영속화되었는가?

다음으론 다양한 패턴에 대응해서 고정적인 HMB 크기는 앱 성능을 저해할 수도 있으니, 동적으로 조절해야 할 수 있어야 한다.

마지막으론 일반적인 storage hierarchy에선 storage가 slave이므로 통신을 주도적으로 이끌어 나가지 못하는 점을 언급한다. 저자들은 NVMe SSD로부터 호스트로의 정보 전달이 가능하게 함으로써 앞서 말한 동적 크기 조절을 수행할 수 있도록 수정이 필요하다고 언급한다.

## 2. FlexHMB

![Fig. 3](../assets/img/posts/2026-12-09/fig3.png)

Fig. 3은 저자들의 제안 기법을 보여준다. 전체 구성 요소는
1. **WB manager**
	- HMB 영역을 관리하는 **Control plane**과 데이터를 전달하는 **Data plane**으로 구분한다.
	- 실제 데이터를 저장하는 **Local WB**와 이를 조정하는 요청을 담는 **MCP**와 통신한다.
2. **HMB manager**
	- HMB 영역의 크기를 동적으로 조절하기 위해, `expand`, `shirnk`라는 새로운 NVMe cmd를 추가하였다.
	- **RQ**(Reverse Queue)를 통해 SSD to Host의 역방향 요청이 가능해진다.
3. **Local WB & MCP**
	- Lock 경합 및 병렬성을 위해 NVMe SQ/CQ가 코어마다 존재하므로 HMB 영역도 각 코어마다 고정된 크기의 **local WB**를 배치해 동일한 효과를 얻고자 한다.
	- **MCP**(Metadata Communication Protocol)을 통해 Local WB의 청크 주소와 길이 등을 주고 받는다.

### 2.1 WB Manager

![Fig. 4](../assets/img/posts/2026-12-09/fig4.png)

Fig. 4는 FlexHMB에서 `write()` requests의 처리 과정을 보여준다.

앞서 설명한 것과 같이, local WB는 각 코어마다 배치되어 있으며, 내부적으로 여러 chunk가 연결된 linked-list 구조를 보여준다.
- FIFO 방식이므로 `head`에는 가장 먼저 처리되어야 할 데이터가 저장되고 `tail`은 free space의 위치를 나타낸다.

신기한 것은 **flash controller**가 local WB의 할당을 수행하고 데이터 복사는 **NVMe driver**가 마무리한다.
- 기존 write-back 흐름 상으로는 write command에 데이터가 위치한 페이지의 **DMA address**만 전달하여 controller 내의 DMA engine을 통해 데이터를 SSD 내부 버퍼로 읽어온다.
	- ~~즉, **Host(submit write reqs) -> SSD(alloc local WB) -> Host(copy to & notify) -> SSD** 순으로 동작하는 것으로 보인다.~~
- Write cmd의 완료 응답을 받고 나서 MCP를 읽고 복사하는 건 맞지만, SSD로 별도의 알림은 주지 않는다.

이때, 호스트에게 할당 정보를 전달하기 위해 (b)의 **MCP**를 활용한다. **8 바이트의 메모리 주소**와 **길이**를 드라이버로 전달한다고 되어 있는데, 별도의 알림이 발생하는지 명시되어 있진 않다.
- 할당 정보를 CQ에 **Piggy-back**을 통해 전달하기엔 response 내의 남은 예약 공간이 8 바이트 뿐이라 별도의 큐가 필요하다고 한다.

Read 요청에서는 local WB에 요청한 데이터가 있는지 확인하기 위해 controller 내부에 write 요청의 정보를 저장해 두는 **linked-list**를 유지한다.
- LPN, length, memory address를 추적하며, SRAM 내부에 위치한다.
- 또한, crash로 인해 데이터 손실이 발생할 수 있으므로 신뢰성을 보장하진 않는다.
	- `write()` 이후 `read()`로 데이터를 읽었음에도 crash 이후 다시 `read()`를 수행하면 이전 데이터가 보일 수 있다는 의미다.

### 2.2 Write Transaction

![Fig. 5](../assets/img/posts/2026-12-09/fig5.png)

저자들은 **Order consistency**를 지키기 위해 **Transaction ID**(trID)를 도입하였다. SSD로 전달되는 모든 write request에 trID를 부여한다.
- trID는 OOB(Out-of-Band) 영역에 trID와 transaction에 포함된 NAND page 수가 기록되어 있다.

이를 통해, 저자들은 crash 발생 후 trID를 읽고 완료되지 않은 transaction과 이후 transaction 들을 모두 폐기한다.

이때 file A의 0-16KiB에 over-write를 제출하여 SSD 내부에서 transaction과 GC(Garbage Collection)가 함께 동작 중일 때 crash가 발생하게 되면 데이터 손실이 발생할 수 있다.
- 아직 transaction이 완료되지 않은 상태에서 GC가 stale page를 invalid page로 만드는 경우.

저자들은 이를 막기 위해 해당 stale page들은 GC가 불가능하게 막는다.

또한, **Request fast-forwarding** 기법을 통해 HMB WB가 가득 차면 TLC/QLC NAD page로 write request를 전달한다.

### 2.3 HMB Manager

![Fig. 6](../assets/img/posts/2026-12-09/fig6.png)

마지막으론 **HMB manager** 기반의 동적 HMB 크기 조절이다. HMB manager는
1. **DAM**(Detact and Arbitor Module):
	- Flushing BW(논문에선 138 MB/s)와 HMB chunk를 할당하는데 걸리는 180 us를 기반으로 확장, 축소 요청을 보낸다.
	- 증가 및 감소 임계를 유지하며, 정확한 수식은 공개되어 있지 않다.
2. **ERM**(Expanse and Release Module): 
	- DAM을 통해 받은 매개변수를 기반으로 HMB chunk 할당 및 해제를 수행한다.

> Fig. 6에서 ERM과 DAM의 위치만 바꾸면 논문의 설명과 동일해진다. 논문에선 DAM과 ERM의 위치를 그림과 반대로 설명한다.

또한, SSD controller 기반의 조정을 위해 host to SSD 방향이 아닌 SSD to host 방향의 **RQ**(Reverse Queue)를 도입한다.
- SSD에서 host로 전달하려는 정보의 크기가 CQ의 rsvd 크기보다 커서 이런 구조가 필수적이었다.

## 3. Evaluation

![Table 1](../assets/img/posts/2026-12-09/table1.png)

저자들은 TABLE 1과 같은 환경을 모사하여 아래와 같은 비교군을 만들어서 성능과 효율성, 오버헤드를 비교한다.

| 비교군             | SLC WB | SRAM WB | Host DRAM WB | 동적 조절 | Fast-Forwarding |
| --------------- | ------ | ------- | ------------ | ----- | --------------- |
| SLC-L           | 384 MB | —       | —            | ×     | —               |
| SLC-M           | 512 MB | —       | —            | ×     | —               |
| SLC-H           | 8 GB   | —       | —            | ×     | —               |
| Hybrid-L        | 384 MB | 2 MB    | —            | ×     | —               |
| Hybrid-M        | 512 MB | 2 MB    | —            | ×     | —               |
| Hybrid-H        | 8 GB   | 2 MB    | —            | ×     | —               |
| HM-Buffer       | —      | —       | 제한 없음        | —     | —               |
| FlexHMB-N       | —      | —       | 0 MB         | —     | —               |
| FlexHMB-L-noF   | —      | —       | 384 MB       | ×     | ×               |
| FlexHMB-L-F     | —      | —       | 384 MB       | ×     | ○               |
| FlexHMB-M-noF   | —      | —       | 512 MB       | ×     | ×               |
| FlexHMB-M-F     | —      | —       | 512 MB       | ×     | ○               |
| **FlexHMB-D-F** | —      | —       | 최대 512 MB    | ○     | ○               |
| FlexHMB-LE      | —      | —       | 최대 64 MB     | ○     | ○               |

| 접미사   | 의미                 | 설정                     |
| ----- | ------------------ | ---------------------- |
| `L`   | Low                | 384 MB WB              |
| `M`   | Medium             | 512 MB WB              |
| `H`   | High               | 8 GB WB                |
| `D`   | Dynamic            | localWB 크기 동적 조절       |
| `noD` | No Dynamic         | localWB 크기 고정          |
| `F`   | Fast-Forwarding    | WB 공간 부족 시 NAND에 직접 쓰기 |
| `noF` | No Fast-Forwarding | WB 공간이 확보될 때까지 대기      |
| `N`   | No Buffer          | Write Buffer 미사용       |
| `LE`  | Low-End            | 최대 64 MB WB, D와 F 적용   |

각 비교군이 표로 설명되어 있지 않아 읽기 힘들었다.

![fig8](../assets/img/posts/2026-12-09/fig8.png)

Fig. 8은 각 애플리케이션 및 동작에 따른 write(a), read(b) latency를 보여준다. 전체적으로 **FlexHMB-D-F**가 낮은 write, read 모두 낮은 latency를 보여주는데, **install, office**의 write latency에서 `noF`가 높은 지연을 유발한다.

저자들은 *the busy localWBs force write requests to queue until sufficient buffer space becomes available.* 로 per-core로 나뉜 local WB 중 일부에 요청이 집중된 상태가 발생하기 때문이며, `L-F`가 `L-noF`에 비해 지연이 **97%** 감소된 것으로 원인을 설명한다.

나머지 실험들은 *tail latency, capacity & longevity, memory usage, CPU usage* 등을 설명하나 특이하다고 할 만한 결과가 없어서 여기까지만 정리한다.

## 결론

Mobile flash의 하드웨어 제약과 이를 해결하기 위한 SLC buffer의 문제점을 잘 파악하여 HMB와 융합시킨 연구였다. 성능 뿐만 아니라 flash의 용량, 수명까지 고려한 점이 좋은 연구 포인트였다.