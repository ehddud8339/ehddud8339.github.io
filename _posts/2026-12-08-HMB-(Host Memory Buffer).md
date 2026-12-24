---
layout: post
title: HMB (Host Memory Buffer)
date: 2026-12-08
categories:
  - 연구
tags:
  - SSD
  - DRAM
  - DRAM-less
  - NVMe
---

최근 AI의 폭발적인 발전으로 인해 DRAM(Dynamic Random Access Memory)의 가격이 크게 올랐다. 작년에 산 노트북이 여전히 가격 방어가 될 정도로 체감이 된다.

> 최신 DDR5 32GB DRAM의 가격이 **무려 70 만원 대**를 형성하고 있다.(https://prod.danawa.com/info/?pcode=20644043)

SSD도 속도와 쓰기 효율을 높이기 위해 내부적으로 **DRAM**을 사용한다.
- L2P(Logical to Physical) mapping cache
- Write buffer & read cache
- Maintains FTL metadatas

다만 DRAM의 가격 상승과 여러 가지 이유로 인해 **DRAM-less SSD**가 떠오르고 있다. SSD 내부 DRAM을 제거하면 다음과 같은 장, 단점이 있다.
- **장점:**
	- 낮은 생산 단가
	- 발열 제어
	- PCB(Printed Circuit Board) 공간 효율성 증가
- **단점:**
	- 낮은 성능

대표적인 SSD 설계 및 생산 회사인 Samsung 제품을 예로 들면,
- **[Samsung 990 Pro 1TB](https://download.semiconductor.samsung.com/resources/data-sheet/Samsung_NVMe_SSD_990_PRO_Datasheet_Rev.1.0_10129514049640.pdf#page=3)** 는 전용 **DRAM 1GB**(전체 용량의 0.1%)를 탑재한 TLC SSD이며,
- **[Samsung 990 Evo Plus 1TB](https://download.semiconductor.samsung.com/resources/data-sheet/samsung_nvme_ssd_990_evo_plus_datasheet_rev.1.0_10139908982624.pdf#page=3)** 는 전용 DRAM 없이 **HMB**(Host Memory Buffer)를 사용하는 TLC SSD다.

> 990 Evo Plus 1TB는 990 Pro 1TB와 명시된 스펙 상 큰 차이가 없다. 
> 완전히 동일한 환경에서 실험한 것이 아닌 점, SLC(Single Level Cell) cache를 활용한다는 점에서 납득이 가능하다.

하지만, 동일한 환경이란 가정 하에 앞서 언급했던 것처럼 SSD는 내부 DRAM을 다양한 용도로 활용하기 때문에 이를 제거했을 때 성능이 저하될 수 있다.

이러한 문제를 해결하기 위해 **NVMe**(Non-Volatile Memory Express)는 호스트의 메모리를 빌려서 사용하는 **HMB** 기술을 제공한다.
- 2014년 NVMe 1.2에 최초로 도입되었고, 최신까지 유지되고 있다. 
- 최신 [NVMe spec](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-Revision-2.4-Ratified-2026.07.31.pdf) 기준 515 쪽에 HMB와 관련된 내용이 나온다. 

HMB의 개념은 어려울 것 없이, *"DRAM이 없다고? 그럼 호스트 DRAM 빌려 쓰면 되지."* 로 설명이 된다. 그럼 HMB를 켜기만 하면, 성능이 무조건 좋아질까?
- ~~그리고 RAM이 부족하다고 난리인데, 호스트라고 다른 상황일까?~~ 

그건 또 아니다. 결국에는 이 HMB를 어떻게 활용할 것인지는 **SSD의 컨트롤러가 결정**한다. 즉, **vendor-specific**한 기술이다.
- 똑같은 기술을 적용해도 소프트웨어에 따라서 성능이 크게 달라진다는 의미다.

> 2017년 삼성에서 제안한 기술인 **HPB**(Host Performance Booster)와는 다르다.
>  HPB는 NVMe가 아닌 JEDEC 기반의 UFS(Universal Flash Storage)에서 **L2P mapping caching**이라는 명확한 목적을 가지고 제안되었다. [논문](https://www.usenix.org/conference/hotstorage17/program/presentation/jeong)
>  또한, HMB와 같이 SSD 컨트롤러가 아닌 **UFS 드라이버**(Driver)가 HPB에 접근할 수 있다는 점에서 차이가 있다.

![HMB_overview|577](../assets/img/posts/2026-12-08/HMB_overview.png)

위의 그림은 인터넷에 있던 여러 HMB figure를 조합해서 그린 개념도다.
1. 호스트의 CPU가 NVMe SSD에게 NVMe CMD를 제출하면 
2. SSD는 해당 CMD에 적합한 동작을 수행한다.
	- CMD 해석 및 호스트 측 버퍼에서 DMA read 수행
3. 2번 과정에서 SSD 컨트롤러의 미리 정의된 동작에 따라서,
	- L2P 매핑 엔트리 또는 TP(Translation Page)를 HMB에 저장하거나
	- 호스트 버퍼에서 HMB로 DMA write를 수행하는 등을 수행한다.

NVMe spec에서 *"After a successful completion of a Set Features command enabling the host memory buffer"* 를 보면 `Set Feature`라는 NVMe command를 통해 HMB를 활성화할 수 있다는 것을 확인할 수 있다.

Linux v6.8 기준으로 `drivers/nvme/host/pci.c, core.c` 를 보면 NVMe 장치와 관련된 코드를 볼 수 있다.

```C
// core.c
static int nvme_init_identify(struct nvme_ctrl *ctrl)
	...
	} else {
		// SSD가 요구하는 HMB 크기 (== 0 -> HMB 지원 X)
		ctrl->hmpre = le32_to_cpu(id->hmpre);
		// SSD가 요구하는 최소 HMB 크기
		ctrl->hmmin = le32_to_cpu(id->hmmin);
		// HMB를 영역으로 나누었을 때, 각 영역의 크기
		ctrl->hmminds = le32_to_cpu(id->hmminds);
		// SSD가 지원하는 최대 메모리 영역 descriptor 개수
		ctrl->hmmaxd = le16_to_cpu(id->hmmaxd);
	}
	...
// pci.c
int nvme_init_ctrl_finish(struct nvme_ctrl *ctrl, bool was_suspended)
	...
	// NVMe device에서 설정 값들을 읽어오고 호스트에서도 동일하게 초기화
	ret = nvme_init_identify(ctrl);
	if (ret)
		return ret;
	...
	result = nvme_setup_host_mem(dev);
	if (result < 0)
		goto out_disable;
	...
static int nvme_set_host_mem(struct nvme_dev *dev, u32 bits)
	...
	// OPCODE 및 여러 configuration을 설정하고 Set Features 명령 제출
	c.features.opcode	= nvme_admin_set_features;
	// fid(function id) 기능 식별 용도
	c.features.fid		= cpu_to_le32(NVME_FEAT_HOST_MEM_BUF);
	// 활성화?
	c.features.dword11	= cpu_to_le32(bits);
	// 할당받은 HMB 크기
	c.features.dword12	= cpu_to_le32(host_mem_size);
	// DMA 하위 & 상위 32비트
	c.features.dword13	= cpu_to_le32(lower_32_bits(dma_addr));
	c.features.dword14	= cpu_to_le32(upper_32_bits(dma_addr));
	// Descriptor 개수
	c.features.dword15	= cpu_to_le32(dev->nr_host_mem_descs);
	...
```

**Descriptor는 왜 필요한 걸까?**

보통 HMB는 64MiB에서 128MiB 정도를 할당 받는데, 물리적으로 연속적인 메모리를 할당받는 게 어려울 수 있다.

그러므로 반드시 연속적인 메모리를 할당받는 게 아니라 여러 청크 단위의 메모리를 할당받고 각 메모리의 시작 주소와 길이를 descriptor list에 기입해 두면 SSD가 DMA read 또는 write를 수행할 수 있다.
- 즉, DMA 주소가 아니라 DMA 주소가 기입된 리스트의 주소를 제공한다.

```C
// nvme.h
struct nvme_host_mem_buf_desc {
	__le64			addr;
	__le32			size;
	__u32			rsvd;
};
```

DMA 위치를 찾아갈 때에는 `((uint64_t)DW14 << 32) | (DW13 & ~0xfu)`로 시작 주소를 찾고, descriptor entry(16Byte) 씩 움직인다.

![HMB_alloc_fig|383](../assets/img/posts/2026-12-08/HMB_alloc_fig.png)

나는 HMB를 지원하는 하드웨어가 없으므로 [FEMU](https://github.com/MoatLab/FEMU) 를 활용하여 HMB를 사용해보자. HMB를 활성화하려면 기본 설정에 `hmpre`를 원하는 크기로 맞춰야 한다.

FEMU 설정 중에 HMB와 관련된 설정을 찾아보면, `hmb_mb`와 `hmb_ns`가 존재한다.

| Property | Type     | Default | Description                                                                                                                                                     |
| -------- | -------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hmb_mb` | `uint32` | `0`     | bbssd with mapping=dftl: CMT capacity and advertised Host Memory Buffer size in MiB. When enabled by the host, every CMT lookup adds hmb_ns. 0 (default) is off |
| `hmb_ns` | `int32`  | `1000`  | with hmb_mb, ns per mapping lookup in the Host Memory Buffer, the PCIe round trip; 0 or more (default 1000)                                                     |

HMB의 크기를 설정하는 것과 HMB 접근 지연을 설정하는 옵션이 있다.
- **DFTL**(Demand-base Flash Translation Layer)는 NAND page buffer에 TP를 읽어 오고, 그 중 miss가 발생한 L2P entry만 가져오는 기법이다. [논문](https://dl.acm.org/doi/10.1145/1508244.1508271)
- 하지만, FEMU 코드 상으로는 **SFTL**(Spatial-locality-aware FTL) 방식으로 전체 TP를 CMT(Cached Mapping Table)에 유지한다. [논문](https://ieeexplore.ieee.org/document/5937215)

FEMU drive 설정에 `hmb_mb=64`를 추가하고 실행시켜 보면, 제대로 실행이 되지 않는다.

```C
// femu.c
static void femu_realize_steps(PCIDevice *pci_dev, Error **errp)
	...
    /* hmb_mb holds the whole mapping table: 8 bytes per page */
    // n->mbe는 dram backend로 hmb 크기가 dram backend 보다 작다면
    // 전체 매핑 테이블에 들어가지 않으니 실행할 수 없다는 의미다.
    if (n->hmb_mb && n->mbe &&
        (uint64_t)n->hmb_mb * MiB <
        (uint64_t)n->mbe->size / ((uint64_t)n->bb_params.secsz *
                                  n->bb_params.secs_per_pg) * 8) {
        error_setg(errp, "hmb_mb %u MiB is smaller than the mapping table "
                   "of this device (8 bytes per page)", n->hmb_mb);
        femu_realize_undo(n);
        return;
    }
	...
```

그럼 위 코드를 주석 처리하고, CMT 관련 코드에 `hmb_mb != 0`인 경우에는 `hmb_ns`를 추가로 더해주는 걸로 설정하자.
- 그리고, 이 코드를 통해 FEMU에서도 HMB를 **L2P caching** 용도로 활용한다는 걸 알 수 있다.

`hw/femu/femu.c, ftl.c, ftl-map-tp.c, ftl-datapath.c`를 수정해서 실행한다.

FEMU에 접속한 후 `nvme-cli` 명령어를 통해 해당 정보들을 확인해보면, 아래와 같이 설정이 된 것을 알 수 있다.

```Bash
femu@femu-guest:~$ sudo nvme get-feature /dev/nvme0 -f 0x0d -s 0 -l 4096 -H
get-feature:0x0d (Host Memory Buffer), Current value:0x00000001
        Enable Host Memory (EHM): Enabled
        Host Memory Descriptor List Entry Count (HMDLEC): 16
        Host Memory Descriptor List Address     (HMDLAU): 0x1
        Host Memory Descriptor List Address     (HMDLAL): 0x10f7000
        Host Memory Buffer Size                  (HSIZE): 16384
femu@femu-guest:~$ sudo nvme id-ctrl /dev/nvme0 | rg -i 'hmpre|hmmin|hmminds|hmmaxd'
hmpre     : 16384
hmmin     : 16384
hmminds   : 0
hmmaxd    : 4096
```

설정을 완료하고 보니, 사실상 64MiB 내부 DRAM(`hmb_ns` 만큼의 지연이 발생하는)를 L2P caching 용도로 활용하는 것과 다를 바가 없다.
- 이 상태에선 추가 실험을 수행해도 큰 의미가 없을 것 같다.

추가로 논문을 읽은 다음 어떻게 활용해볼지 생각해보자.

### 2026-12-09

새로운 SSD를 사용할 기회가 왔다. [Samsung 990 1TB](https://www.itgm.co.jp/cwp2/wp-content/uploads/2026/06/Samsung-NVMe-SSD-990-Datasheet_v1.0R.pdf#page=3)로 앞서 설명한 Samsung 990 Evo Plus와 달리 NAND QLC를 사용한다고 한다. 현재 보유하고 있는 하드웨어는 **Samsung 990 Pro**와 **Samsung 990** 두 가지로 성능 차이를 보면, 아래와 같다.
- QLC를 사용한다는 정보는 공식이 아니라, [TECHPOWERUP](https://www.techpowerup.com/ssd-specs/samsung-990-1-tb.d2849)에서 찾았다.
- 어떻게 알아낸 건지는 모르겠지만, 이후 FEMU에서 동일한 상황을 모사할 때에도 도움이 될 것 같다.

| I/O Pattern | Samsung 990 Pro 1TB | Samsung 990 1TB    | Samsung 990 Evo Plus 1TB |
| :---------: | ------------------- | ------------------ | ------------------------ |
|  Seq. Read  | 7,450 MB/s          | 7,150 MB/s (-4%)   | 7,150 MB/s (-4%)         |
| Seq. Write  | 6,900 MB/s          | 6,450 MB/s (-6%)   | 6,300 MB/s (-9%)         |
| Rand. Read  | 1,200K IOPS         | 700K IOPS (-42%)   | 850K IOPS (-29%)         |
| Rand. Write | 1,550K IOPS         | 1,100K IOPS (-29%) | 1,350K IOPS (-13%)       |

NAND flash 종류의 차이와 DRAM 여부가 생각보다 순차 접근에서는 큰 영향을 보이지는 않는다.
임의 접근에서는 큰 체감이 될 정도로 차이가 나는데, HMB로 얼마나 회복할 수 있는지 실험을 해보자.

HMB로 인한 성능 정도가 어느정도인지 확인하기 위한 실험 설계는 광운대학교 김규식 박사님의 [KCI 논문](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002488501), [SCI 논문](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0229645)을 참고할 수 있다.

```Bash
❯ sudo dmesg
...
[    2.381772] nvme nvme2: allocated 64 MiB host memory buffer.
[    2.415365] nvme nvme2: 16/0/0 default/read/poll queues
...
❯ sudo nvme list
Node                  SN                   Model                                    Namespace Usage                      Format           FW Rev
--------------------- -------------------- ---------------------------------------- --------- -------------------------- ---------------- --------
/dev/nvme0n1          S5GZNC0RA07211L      Samsung SSD 980 PRO 250GB                1          99.15  GB / 250.06  GB    512   B +  0 B   3B2QGXA7
/dev/nvme1n1          S7HDNJ0Y836428D      Samsung SSD 990 PRO 1TB                  1         127.80  MB /   1.00  TB    512   B +  0 B   5B2QJXD7
/dev/nvme2n1          S819NT0LA62325B      Samsung SSD 990 1TB                      1           0.00   B /   1.00  TB    512   B +  0 B   0B2QLXL7
```

위와 같은 환경에서 `/dev/nvme2n1`을 타겟으로
1. HMB 활성화 여부에 따른 성능과
2. 어떤 용도로 사용될지 알아보자.

아마도 L2P mapping cache로 활용되고 있을 가능성이 매우 높으니, [KCI 논문](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002488501)의 4.1과 4.4를 따라서 한 번 실험해보자. 실험 환경은 아래와 같이 설정한다.

|    Parameters    | Descriptions                                               |
| :--------------: | ---------------------------------------------------------- |
|     Hardware     | Samsung SSD 990 1TB                                        |
|     Software     | Raw device (no filesystem, page cache)                     |
| Active CPU Cores | Use CPU core 16 only (`cpus_allowed`)                      |
|     Threads      | 1                                                          |
|  Total I/O size  | 32GB                                                       |
|    Block Size    | Sequential accesses use 128KB &<br>Random accesses use 4KB |

결과는 아래와 같다.

|  Workloads  | HMB On (MB/s) | HMB Off (MB/s)  |
| :---------: | ------------- | --------------- |
|  Seq. Read  | 858           | 861             |
| Seq. Write  | 2184          | 2252 **(-3%)**  |
| Rand. Read  | 54.3          | 27.5 **(-49%)** |
| Rand. Write | 396           | 118 **(-70%)**  |

Random에선 HMB를 키냐 안 키냐의 차이가 엄청나게 발생한다. 심지어 이의로 random write에서 성능이 큰 폭으로 떨어졌다.

### References

몇몇 참고 자료들

Host Memory Buffer (HMB) based SSD란? 개념 정리 ([https://melonicedlatte.com/2020/07/01/161700.html](https://melonicedlatte.com/2020/07/01/161700.html))

Host Memory Buffer 호스트 메모리 버퍼 ([https://www.gunet.co.kr/glossary/host-memory-buffer/](https://www.gunet.co.kr/glossary/host-memory-buffer/))

NAND Flash 101: Host Memory Buffer ([https://phisonblog.com/host-memory-buffer-2/](https://phisonblog.com/host-memory-buffer-2/))

**호스트 메모리 버퍼를 활용한 NVMe SSD의 입출력 성능 향상 연구**; 저자 김규식, 광운대학교 ([https://kw.dcollection.net/public_resource/pdf/200000301041_20261127112506.pdf](https://kw.dcollection.net/public_resource/pdf/200000301041_20261127112506.pdf))