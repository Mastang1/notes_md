

# Yocto 构建体系心智模型：动态执行时序与多 Machine 打包逻辑

## 一、 动态执行序列图与详细说明

执行 `bitbake my-target-image` 时，BitBake 先解析元数据与任务依赖图（DAG），再按调度顺序推进单组件构建、拆包入库、Rootfs 组装与镜像打包。

  

代码段

```mermaid
sequenceDiagram
    autonumber
    actor Dev as 工程师 (CLI)
    participant BB as BitBake 调度器
    participant Rec as 组件 Recipe (pkg A / B)
    participant PkgRepo as 包仓库 (tmp/deploy/pkgtype)
    participant Rootfs as Rootfs 构建器 (do_rootfs)
    participant ImgPkg as 镜像打包器 (image_types / wic)
    participant Out as 镜像输出 (tmp/deploy/images/MACHINE)

    Dev->>BB: bitbake my-target-image (当前 MACHINE)
    BB->>BB: 解析 conf / machine / layer / bb / bbappend 生成任务图

    par 并行构建依赖组件 (pkg A, pkg B)
        BB->>Rec: do_fetch -> do_unpack -> do_patch
        BB->>Rec: do_configure -> do_compile
        BB->>Rec: do_install (写入伪根目录 D)
        BB->>Rec: do_package (按 PACKAGES & FILES 拆分子包)
        Rec->>PkgRepo: do_package_write_* (生成 rpm/ipk/deb 包)
    end

    BB->>Rootfs: 触发 image 配方的 do_rootfs
    Rootfs->>Rootfs: 汇总 IMAGE_INSTALL / IMAGE_FEATURES / RDEPENDS
    Rootfs->>PkgRepo: 拉取匹配的 MACHINE 架构软件包
    PkgRepo-->>Rootfs: 提供子包文件与元数据
    Rootfs->>Rootfs: 在 IMAGE_ROOTFS 解包安装并执行 Postprocess 脚本

    BB->>ImgPkg: 触发 do_image_* (如 ext4 / tar.gz / wic)
    ImgPkg->>Rootfs: 读取 IMAGE_ROOTFS 目录树与属性
    ImgPkg->>Out: 生成最终镜像文件与 .manifest 清单
    Out-->>Dev: 输出可烧录镜像与构建结果
```

### 动态流程详细描述

1. **元数据解析与任务图构建（步骤 1–2）**
    
    - BitBake 读取 `bblayers.conf`、`local.conf`、发行版配置以及当前 `MACHINE` 对应的配置文件，收集所有 `.bb`、`.bbappend`、`.inc` 文件，结合 Override 规则算出每个 Recipe 与 Image 的最终变量值，并建立跨 Recipe 的任务依赖图（例如 `pkg B` 的 `do_configure` 依赖 `pkg A` 的 `do_populate_sysroot`）。
        
2. **组件隔离构建、安装与细粒度拆包（步骤 3–7）**
    
    - 各个被选中的 Recipe 在各自独立的 `${WORKDIR}` 中执行 `do_fetch`、`do_unpack`、`do_patch`、`do_configure`、`do_compile`。
        
    - `do_install` 将编译产物安装到伪根目录 `${D}`（`${WORKDIR}/image`），**此时不会直接修改目标根文件系统**。
        
    - `do_package` 按 `PACKAGES` 顺序和 `FILES:<subpkg>` 规则将 `${D}` 中的文件划分到不同子包，并剥离/分离调试符号（生成 `-dbg`）等；随后 `do_package_write_*` 生成标准安装包（`.rpm`、`.ipk` 或 `.deb`）存入 `tmp/deploy/<pkgtype>/`。若命中 `sstate` 缓存且输入签名未变，可直接复用历史产物跳过重编。
        
3. **声明式组装 Rootfs（步骤 8–11）**
    
    - 当依赖的软件包就绪后，Image 配方的 `do_rootfs` 启动。它综合 `IMAGE_INSTALL`、`IMAGE_FEATURES`、机型相关推荐/必装包以及各包的 `RDEPENDS`，在宿主机上调用对应包管理器工具解析完整依赖闭包。
        
    - 包管理器将选中的子包**解包/安装**到隔离的 `${IMAGE_ROOTFS}` 目录中（`tmp/work/<MACHINE>-<DISTRO>/<image>/<ver>/rootfs/`），并运行 `ROOTFS_POSTPROCESS_COMMAND`（如账号/权限设置、只读根文件系统调整、服务链接配置等）。
        
4. **镜像封装与产物归档（步骤 12–15）**
    
    - `do_rootfs` 完成后，BitBake 依次触发 `IMAGE_FSTYPES` 对应的打包任务（如 `do_image_ext4`、`do_image_tar`、`do_image_wic`）。
        
    - 打包器读取 `${IMAGE_ROOTFS}` 内容，创建文件系统镜像或分区镜像，并将最终镜像文件与 `.manifest` 清单输出到 `tmp/deploy/images/<MACHINE>/`。
        

## 二、 完整心智模型：建包、拆包/解包与多 Machine 打镜像

在日常嵌入式开发中，可以把整个过程看作“零件加工厂（Recipe + 拆包） → 零件货架（Deploy 包仓库） → 整机装配线（Image + Machine）”的三段式流水线：

  

### 1. 建包与拆包（为什么 `install` 不等于进镜像）

- **建包（Build & Install to `${D}`）**：每个组件在自己的工作区完成编译并装入 `${D}`。`${D}` 只是该组件私有的“暂存货架”，不是整机系统。
    
- **细粒度拆包（Package Splitting）**：Yocto 把 `${D}` 拆成主包（`${PN}`）、`-dev`、`-dbg`、`-staticdev`、`-doc` 等子包，打成 `.rpm`/`.ipk`/`.deb` 放入 `tmp/deploy/<pkgtype>/`。
    
    - **好处**：运行时镜像只装主包和必要依赖，不把头文件、静态库、庞大调试符号塞进 Flash；同一套包仓库既能喂给精简量产镜像，也能喂给带调试工具的开发镜像。
        
    - **关键约束**：非默认安装路径的文件需显式加入 `FILES:${PN}`（或自定义子包的 `FILES:<subpkg>`），否则可能漏进包或导致主包为空。
        

### 2. “解包”的双重含义（拆包 vs. 装入 Rootfs 解包）

- **语境 A：配方拆包（Packaging）**：把 `${D}` 里的文件按规则分拣进不同子包并打成安装包。
    
- **语境 B：Rootfs 装配解包（Unpacking into `${IMAGE_ROOTFS}`）**：在 `do_rootfs` 阶段，包管理器从 `tmp/deploy/<pkgtype>/` 取出选中的安装包，解析其 `RDEPENDS` 后**解包展开**到 `${IMAGE_ROOTFS}` 中，再由 `do_image_*` 压制成最终镜像。
    

### 3. 针对不同 `MACHINE` 打镜像的心智模型

当目标硬件从 `machine-A` 切换到 `machine-B` 时，核心变化在于**机型参数、架构/调优（`DEFAULTTUNE`）、硬件驱动/内核配置以及机型专属选包**：

- **架构与目录隔离**：不同 `MACHINE` 或 `DEFAULTTUNE` 会使用对应的工作目录与部署子目录，最终镜像会落在 `tmp/deploy/images/machine-A/` 与 `tmp/deploy/images/machine-B/`，互不覆盖。
    
- **同一份 Recipe / Image 如何适配多 Machine**：
    
    1. **架构无关/通用应用层**：同一份 `.bb` 配方通常无需改动，切换 `MACHINE` 后 BitBake 会用对应目标工具链重新编译打包。
        
    2. **机型差异化配置**：通过 `conf/machine/<machine>.conf` 指定内核、设备树、串口或硬件包；在 Recipe 或 Image 中使用机型覆盖语法（如 `SRC_URI:append:machine-b = "..."`、`IMAGE_INSTALL:append:machine-b = " ..."`）实现精准差异化，避免为每块板子复制一套重复配方。
        
- **一条记忆口诀**：
    
    > **配方编译装 `${D}`，拆包成件入仓库；`MACHINE` 定硬件规则，`IMAGE` 按单拉包解进 `ROOTFS`，最后打包出镜像。**