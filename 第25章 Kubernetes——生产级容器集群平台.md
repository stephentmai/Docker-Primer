# 第25章　Kubernetes——生产级容器集群平台
Kubernetes是由Google团队发起并坚持维护的开源容器集群管理系统，构建在Docker等强大的容器技术基础之上，为用户提供了卓越的应用管理与资源调度能力。如今，Kubernetes已经成为在容器云领域具有最大影响力的开源平台，利用Kubernetes，用户能够轻松构建和管理一个具备扩展性的生产级别的容器云。
在本章中，笔者将详细介绍与Kubernetes相关的关键概念和核心实现组件，还会探讨如何进行有效的安装和部署。通过学习和理解Kubernetes的各种命令，读者能够深入领悟如何在实际生产环境中灵活地运用Kubernetes，以提升应用开发和部署的效率和质量。
![](./image/2026-12-12-23-15-37.png)
Kubernetes是一款由Google公司于2014年开源的容器集群管理工具，采用Go语言编写并遵循Apache V2许可。此项目力图创建一套强大且易用的平台，为基于容器的应用部署和运维管理提供支持。Kubernetes来自希腊语，是“领航员”的意思，按照惯例，经常被缩写为K8S。
自开源以来，Kubernetes迅速获得了多家公司以及容器技术爱好者的广泛关注，已成为当前最优秀的容器集群管理开源项目之一。其中，Microsoft、RedHat、IBM、Docker、Mesosphere、CoreOS以及SaltStack等公司已加入Kubernetes社区，同时它已在box、bay、sap等企业广泛应用，也成为众多容器云项目的基础平台。
Kubernetes的前身—Borg系统，在Google内部已有十多年的应用历程，支持每周处理数十亿规模的容器管理，积累了大量来自生产环境的实践经验。在设计Kubernetes时，开发团队充分吸纳了社区的建议，现在，它由云原生计算基金会(Cloud Native Computing Foundation，CNCF)管理，并以开源项目的形式持续演进。
正是因为这些积累，作为一套分布式应用容器集群系统，Kubernetes拥有鲜明的技术优势：
❑ 精良的API设计和简洁高效的架构，主要组件少而精，各组件间通过接口调用交互。
❑ 提出了基于微服务模式的多层资源抽象模型，兼顾灵活性与可操作性，其提出的Pod模型已被许多平台采用。
❑ 显著的可拓展性，模块化设计易于替换，弹性伸缩能力卓越，单集群即可支持5000个节点，可同时运行150000个Pod。
❑ 高度自动化，实现“所得即所需”​，用户只需通过模板声明服务，便可实现整个生命周期的自动化管理，包括伸缩、负载均衡、资源分配、故障恢复、更新等。
❑ 多环境部署支持，包括虚拟机、物理机部署，并良好地支持如AWS、GCE等常见云平台。
❑ 提供丰富的运维和配置工具，方便用户对集群进行性能测试、问题检查和状态监控。
❑ 自带控制台、客户端命令等工具，为用户与Kubernetes集群交互提供多种途径。
基于Kubernetes，用户可以很容易地实现一套容器云。Kubernetes支持用户通过模板来定义服务配置，用户提交配置模板后，Kubernetes会自动管理（包括部署、发布、伸缩、更新等）应用容器，以保持服务在预定状态下运行，从而实现极高的可靠性，用户无须过多关注底层细节。
Kubernetes目前在github.com/kubernetes/kubernetes进行维护，欢迎全球的开发者和用户共同参与，共享并贡献于这个开源项目的发展。
## 25.1 主要版本历史
2015年7月发布的1.0版本是Kubernetes的第一个正式版本，标志着核心功能已经逐渐成熟稳定，可以正式投入生产环境使用。
2016年3月发布的1.2版本，在性能、稳定性和可管理性上都有了重大的优化和升级，包括对多可用域的支持、监控服务增强、上千物理节点的支持等令人振奋的特性。此后基本上在每个季度末发行一次版本的更新。
1.3版本（2016年6月发布）中增强了多集群之间的联盟(Cross-Cluster FederatedServices)服务，引入了PetSet来支持持久化带状态应用，并支持更大的集群规模。
1.4版本中增强了对带状态应用的支持，完善了多集群联盟的API，增强了安全控制和调度机制。
1.5版本中将PetSet更名为StatefulSet，修复稳定性，进一步提高了节点的鲁棒性和集群的可扩展性。
1.6版本实现了高级调度功能，引入最新的Etcd V3，扩大集群规模为5000个节点。并新增了基于角色的访问控制，支持存储动态分配。
1.7版本增强了安全性、可扩展性和对带状态应用的支持，并改善了网络策略和存储配置。
1.8版本中删除了废弃的功能，如OpenStack LBaaS V1支持，修复大量漏洞。
1.9版本中将apps/v1 Workloads API稳定下来，引入容器存储接口，并改进kube-proxy的ipvs模式以支持更大规模的集群。
1.10版本重点改进了安全性（Kubelet TLS启动）​、存储和网络，改进了监控组件配置，并完成了漏洞修复，提高了稳定性和成熟度。
1.11版本包含网络中的关键功能，开放了SIG-API Machinery和SIG-Node的两个主要功能用于beta测试，并继续增强了过去一直关注的存储功能。
1.12版本中支持Kubelet的证书滚动、新的网络策略，另外，挂载命名空间的传播机制也已成熟。
1.13版本中继续改进Kubernetes的稳定性和可扩展性，同时Kubernetes引入三个主要特性来简化集群管理，包括使用kubeadm、容器存储接口(CSI)和CoreDNS作为默认DNS。
1.14版本重点增强了可扩展性，在Kubernetes上支持更多的工作负载，同时开始正式支持Windows节点。
1.15版本增强了产品代码和特性的可靠性，同时完善对扩展的支持。
1.16版本正式支持用户自定义资源扩展，同时支持了指标注册表，可以更好地记录各项性能指标。
1.17版本正式支持云服务商标签。
1.18版本支持新的pathType域和新的IngressClass资源，同时提供了API服务器的OIDC发现和对Windows节点的增强支持。
1.19版本将支持时间窗口从9个月提升到了12个月，意味着产品质量提升到了新的阶段。新特性包括存储容量跟踪、通用临时数据卷、CSI卷健康监控等。
1.20版本中数据卷快照已经成熟，并且弃用了dockershim。
1.21版本中CronJobs、不可变Secret、Configmap已经成为稳定功能，并且弃用了PodSecurityPolicy和topologyKeys。
1.22版本中正式支持服务器端应用、外部凭据提供者，提升Etcd版本到3.5.0。
1.23版本开始支持IPv4/IPv6双栈，支持新的对象存储API和自动删除状态集附带的持久数据卷。
1.24版本删除了dockershim组件，默认关闭beta状态的API，并且提供签名的发布工件。
1.25版本中正式支持cgroup v2。
1.26版本中开始允许从跨命名空间快照配置卷，支持将准入控制器的规则定义为Kubernetes对象。
1.27版本中镜像仓库从k8s.gcr.io切换到registry.gcr.io，优化了大型集群中kube-proxy的iptables模式性能。
1.28版本增强了可观测性，改进了存储的灵活性和性能，同时提供了更精细的流量控制。
1.29版本优化了调度算法，引入了新的节点健康检查机制，提升了节点的可靠性，同时加强了对敏感数据的保护，改进了凭据管理。
1.30版本原生支持多集群部署，改进了资源配额和限制的管理，支持更多的扩展场景。
1.31版本加强了对集群内通信的加密，提升了整体安全性，同时改进了控制平面的性能，减少了资源消耗。
1.32版本优化了动态资源分配，提升了对GPU、FPGA等硬件资源的支持，同时改进了负载均衡的灵活性。
本书将以最新的Kubernetes 1.32版本系列为主，兼顾新特性进行剖析和实践。
## 25.2 核心概念
要想深入理解Kubernetes的特性和工作机制，首先要掌握Kubernete模型中的核心概念。这些核心概念反映了Kubernetes设计过程中对应用容器集群的认知模型，主要包括操作资源、控制器和辅助概念。
### 25.2.1 操作资源
Kubernetes为了更好地管理应用的生命周期，将不同资源对象进行了进一步的操作抽象。学习使用Kubernetes实际上就是要掌握这些不同的抽象对象。
Kubernetes中每种对象都拥有一个对应的声明式API。对象包括三大属性：元数据(metadata)、规范(spec)和状态(status)。通过这三个属性，用户可以定义让某个对象处于给定的状态（如哪些Pod运行在哪些节点上）以及表现策略（如如何升级、容错）​，而无须关心具体的实现细节。
当使用Kubernetes管理这些对象时，每个对象可以使用一个外部的JSON或YAML模板文件来定义，通过参数传递给命令或API。每个模板文件中将定义apiVersion、kind（如Deployment、Service）​、metadata（包括名称、标签信息等）​、spec（具体的定义）等信息。例如：
![](./image/2026-12-12-23-20-05.png)
![](./image/2026-12-12-23-20-18.png)
基础的操作对象主要包括：
❑ 容器组(Pod)：Kubernetes中进行管理的最小的资源单位，由位于同一节点上的若干容器组成，彼此共享网络命名空间和存储卷(Volume)，是最为基础的概念。与容器类似，Pod是短暂的、随时可变的，通常不带有状态。一般每个Pod中除了应用容器外，还包括一个初始的pause容器，完成网络和存储空间的初始化。
❑ 服务(Service)：对外提供某个特定功能的一组Pod（可通过标签来选择）和所关联的访问配置。由于Pod的地址是不同的，而且可能改变，因此直接访问Pod将无法获得稳定的业务。Kubernetes通过服务提供唯一固定的访问地址（如IP地址或者域名）​，不随后面Pod的改变而变化。用户无须关心具体的Pod信息。
❑ 存储卷(Volume)：存储卷类似Docker中的概念，提供数据的持久化存储（如Pod重启后）​，并支持更高级的生命周期管理和参数指定功能，支持多种本地和云存储类型。
❑ 命名空间(Namespace)：Kubernetes通过命名空间来实现虚拟化，将同一组物理资源虚拟为不同的抽象集群，避免不同租户的资源发生命名冲突，另外可以进行资源限额。
### 25.2.2 控制器
为了方便操作这些基础对象，Kubernetes还引入了控制器(Controller)的高级抽象概念。这些控制器面向特定场景提供了自动管理Pod的功能，用户使用控制器而无须关心具体的Pod相关细节。
控制器抽象对象主要包括：
❑ 副本集(ReplicaSet)：旧版本中叫作复制控制器(Replication Controller)。副本集是一个基于Pod的抽象，使用它可以让集群中始终维持某个Pod的指定副本数的健康实例。副本集中的Pod相互并无差异，可以彼此替换。由于操作相对底层，一般不推荐直接使用。
❑ 部署(Deployment)：自1.2.0版本开始引入，是比副本集更高级的抽象，可以管理Pod或副本集，并且支持升级操作。部署控制器可以提供比副本集更方便的操作，推荐使用。
❑ 状态集(StatefulSet)：管理带有状态的应用。相比部署控制器，状态集可以为Pod分配独一无二的身份，确保在进行重新调配等操作时也不会相互替换。自1.9版本开始正式支持。
❑ Daemon集(DaemonSet)：确保节点上肯定运行某个Pod，一般用来采集日志（如logstash）​、监控节点（如collectd）或提供存储（如glusterd）​。
❑ 任务(Job)：适用于短期处理场景。任务将创建若干Pod，并确保给定数目的Pod最终正常退出（完成指定的处理）​。
❑ 计划任务(CronJob)：用于执行常规计划操作，如备份、生成报告等。类似于Linux系统中的cron任务，它按照给定的时间表（以Cron格式编写）定期运行。
❑ 完成任务清理(Automatic Cleanup for Finished Jobs)：通过限时完成任务清理控制器，可以对完成的任务进行清理工作。
❑ 入口控制器(Ingress Controller)：定义外部访问集群中资源的一组规则，用来提供七层代理和负载均衡服务。
❑ 横向Pod扩展器(Horizontal Pod Autoscaler，HPA)：类似云中的自动扩展组，根据Pod的使用率（典型的如CPU）自动调整一个部署里面Pod的个数，保障服务可用性。
❑ 端点列表(EndpointSlices)：端点列表提供了跟踪集群内网络端点的机制，具有可伸缩性和可扩展性。
### 25.2.3 辅助概念
以下主要是一些与管理资源相关的辅助概念，包括：
❑ 标签(Label)：键值对，可以标记到资源对象上，用来对资源进行分类和筛选。
❑ 选择器(Selector)：基于标签概念的一个正则表达式，可通过标签筛选出一组资源。
❑ 注解(Annotation)：键值对，可以存放大量任意数据，一般用来添加对资源对象的详细说明，可供其他工具处理。
❑ 秘密数据(Secret)：存放敏感数据，例如用户认证的口令等。
❑ 名字(Name)：用户提供给资源的别名，同类资源不能重名。
❑ 持久化存储(Persistent Volume)：确保数据不会丢失。
❑ 资源限额(Resource Quotas)：用来限制某个命名空间下对资源的使用，开始逐渐提供多租户支持。
❑ 安全上下文(Security Context)：应用到容器上的系统安全配置，包括uid、gid、capabilities、SELinux角色等。
❑ 服务账号(Service Account)：操作资源的用户账号。本章后续将分别解释这些核心概念的含义和用法。
## 25.3 资源抽象对象
Kubernetes对集群中的资源进行了不同级别的抽象，每个资源都是一个REST对象，通过API进行操作，通过JSON/YAML格式的模板文件进行定义。
在使用Kubernetes的过程中，要注意积累这些模板文件。在Kubernetes代码包的example目录下自带了十分翔实的示例模板文件，推荐读者参考使用。
### 25.3.1 容器组
在Kubernetes中，并不直接操作容器，最小的管理单位是容器组(Pod)。容器组由一个或多个容器组成，Kubernetes围绕容器组进行创建、调度、停止等生命周期管理。
同一个容器组中，各个容器共享命名空间（包括网络、IPC、文件系统等容器支持的命名空间）​、cgroups限制和存储卷。这意味着在同一容器组中，各个应用可以很方便地相互进行访问，比如通过localhost地址进行网络访问，通过信号量和共享内存进行进程间通信等，类似经典场景中运行在同一个操作系统中的一组进程。可以简单地将一个Pod当作一个抽象的“虚拟机”​，在其中运行若干个不同的进程（每个进程实际上就是一个容器）​。
实现上，是先创建一个gcr.io/google_containers/pause容器并创建相关命名空间，然后创建Pod中的其他应用容器，并共享pause容器的命名空间。
组成容器组的若干容器往往是存在共同的应用目的，彼此关联十分紧密，例如一个Web应用和对应的日志采集应用或状态监控应用。如果单纯把这些相关的应用放一个容器中，又会造成过度耦合，管理升级都不方便。
容器组的经典应用场景包括：
❑ 内容管理、文件和数据加载，缓存管理等。
❑ 日志处理、状态快照等。
❑ 监控代理、消息发布等。
❑ 代理机制，网桥、网卡等。
❑ 控制器、管理器配置以及更新等。
与其他资源类似，容器组是一个REST对象，用户可以通过YAML或者JSON模板来定义一个容器组资源，例如：
![](./image/2026-12-12-23-40-18.png)
可以说，容器组既保持了容器轻量解耦的特性，又提供了调度操作的便利性，在实践中提供了比单个容器更为灵活和更有意义的抽象。
容器组生命周期包括五种状态值：待定(Pending)、运行(Running)、成功(Succeeded)、失败(Failed)、未知(Unknown)。
❑ 待定：已经被系统接受，但容器镜像还未就绪。
❑ 运行：分配到节点，所有容器都被创建，至少一个容器在运行中。
❑ 成功：所有容器都正常退出，不需要重启，任务完成。
❑ 失败：所有容器都退出，至少一个容器是非正常退出。
❑ 未知：未知状态，例如所在节点无法汇报状态。
### 25.3.2 服务
服务(Service)可以给集群中的网络应用提供外部可访问能力。
服务的提出主要是要解决Pod地址可变的问题。由于Pod随时可能出现故障，并可能在其他节点上被重启，它的地址是不能保持固定的，因此，用一个服务来代表提供某一类功能（可以通过标签来筛选）的一些Pod，并分配不随Pod位置变化而改变的虚拟访问地址(Cluster IP)。这也符合微服务的理念。
典型地，比如网站的后端服务，可能有多个Pod都运行了后端处理程序，它们可以组成一个服务。前端只需要通过服务的唯一虚拟地址来访问即可，而无须关心具体是访问到了哪个Pod。可见，服务与负载均衡器实现的功能很相似。
根据访问方式的不同，服务可以分为如下几种类型：
❑ ClusterIP：提供一个集群内部的地址，该地址只能在集群内解析和访问。ClusterIP是默认的服务类型。
❑ NodePort：在每个集群节点上映射服务到一个静态的本地端口（默认范围为30000～32767）​。从集群外部可以直接访问，并自动路由到内部自动创建的ClusterIP。
❑ LoadBalancer：使用外部的路由服务，自动路由访问到自动创建的NodePort和ClusterIP。
❑ ExternalName：将服务映射到externalName域指定的地址，需要1.7以上版本kube-dns的支持。
组成一个服务的Pod可能是属于不同的复制控制器的，但服务自身是不知道复制控制器的存在的。
同样地，服务也是一个REST对象，用户可以通过模板来定义一个服务资源：
![](./image/2026-12-12-23-43-31.png)
![](./image/2026-12-12-23-43-41.png)
这个模板会筛选所有带有标签app:webApp的Pod作为web-service，对外呈现的访问端口为80，映射到Pod的80端口上。
创建服务后，服务会被自动分配一个集群地址(Cluster IP)，这个地址并不绑定到任何接口，而是作为访问服务的抽象地址。访问该地址，会被映射到Pod的实际地址，这将通过Kube-Proxy进程实现。每个节点上都会运行一个Kube-Proxy进程，负责将到某个服务的访问给代理或者均衡到具体的Pod上去。同时，会为每一个服务创建环境变量，指向集群地址；或者在DNS中注册该服务的集群地址。
也许会有用户考虑使用DNS方式来替代服务的集群IP机制，这是完全可以的，Kubernetes也提供了基于SkyDNS的插件支持，但是要处理好DNS查找的缓存过期时间问题。当某个Pod发生变化时，要让客户端本地的DNS缓存过期。
另外，服务支持进行不同类型的健康检查（通过容器spec中的LIVENESSPROBE或READINESSPROBE字段定义）​，目前包括三种类型：
❑ 通过HTTP获取资源是否成功。
❑ 在容器中执行指定命令，返回值是否为0。
❑ 打开给定Socket端口是否成功。
探测的结果可能为成功、失败或未知。其中，LIVENESSPROBE字段反映的是容器自身状态，如果配置了重启策略，则失败状态会触发自动重启；而READINESSPROBE字段则用来反映容器内的服务是否可用。
### 25.3.3 存储卷
存储卷即容器挂载的数据卷，有与Pod一致的生命周期，在Pod生存过程（包括重启）中，数据卷跟着存在；Pod退出，则数据卷跟着退出。
几个比较常见的数据卷类型包括，ConfigMap、emptyDir、hostPath和nfs。
❑ ConfigMap：ConfigMap提供了一种将配置数据注入Pod的方法。存储在ConfigMap中的数据可以在ConfigMap类型的卷中引用，然后由在Pod中运行的容器化应用程序使用。
❑ emptyDir：当Pod创建的时候，在节点上创建一个空的挂载目录，挂载到容器内。当Pod从节点离开（例如删除掉）的时候，挂载目录内的数据被自动删除。节点上的挂载位置可以为物理硬盘或内存。这一类挂载适用于非持久化的存储，例如与Pod任务相关的临时数据等。除此之外，其他存储格式大多是持久化的。
❑ hostPath：将节点上某个已经存在的目录挂载到Pod中，Pod退出后，节点上的数据将保留。
❑ nfs：使用NFS协议的网络存储，也是持久化数据存储。
其他类型还包括cephfs、downwardAPI、fibre channel、iscsi、local等。
持久化的存储以插件的形式提供为PersistentVolume资源，用户通过请求某个类型的PersistentVolumeClaim资源，来从匹配的持久化存储卷上获取绑定的存储。
资源定义仍然通过YML或JSON格式的模板文件实现，例如定义一个持久化存储卷：
![](./image/2026-12-12-23-45-46.png)
### 25.3.4 控制器
控制器是基于对所操控对象的进一步抽象，附加了各种资源的管理功能，目前主要包括部署、副本集、状态集、Daemon集、任务等。所有的控制器实现都可以在https://github.com/kubernetes/kubernetes/tree/master/pkg/controller 上找到。
**1.部署和副本集**
部署(Deployment)和副本集(ReplicaSet)都适合于长期运行的应用类型。
在Kubernetes看来，Pod资源是可以随时出现故障的，并不一定要保证Pod的运行，而是在发生失败后重新生成。Kubernetes通过复制控制器来实现这一功能。
用户申请容器组后，复制控制器将负责调度容器组到某个节点上，并保证它的给定份数正常运行。当实际运行的Pod份数超过限制，则终止某些Pod；当不足时，则创建新的Pod。一般建议，即使Pod份数是1，也要使用复制控制器来创建，而不是直接创建Pod。
可以将副本集类比为进程的监管者，只不过它不仅能保持Pod的持续运行，还能保持集群中给定类型Pod同时运行的个数为指定值。
Pod是临时性的，可以随时被副本集创建或销毁，这意味着通过Pod自身的地址访问应用是不能保证一致性的。Kubernetes通过服务的概念来解决这个问题。
从1.2版本开始，Kubernetes将正式引入部署机制来支持更灵活的Pod管理，从而让用户无须直接与复制控制器打交道。
部署代表用户对集群中应用的一次更新操作，在副本集的基础上还支持更新操作。
每次滚动升级(rolling-update)，会自动将副本集中旧版本的Pod逐渐替换为新版本。
另外，副本集也可以支持成为横向Pod扩展器的操作对象。
**2.状态集**
状态集(StatefulSet)是1.5版本开始引入的新概念。通常情况下，使用容器的应用都是不带状态的，这意味着部署同一个应用的多个Pod彼此可以替换，而且生命周期可以是很短暂的。任何一个Pod退出后，Kubernetes在集群中可以自动创建一个并按照调度策略调度到节点上。对于无状态的应用，关注的主要是副本的个数，而不关心名称、位置等。与此对应，对某些应用需要关注Pod的状态（包括各种数据库和配置服务等）​，挂载独立的存储。一旦某个Pod故障退出，Kubernetes会创建同一命名的Pod，并挂载原来的存储，以便Pod中的应用继续执行，实现了该应用的高可用性。
状态集正是针对这种需求设计的，提供比副本集和部署更稳定可靠的运行支持。
**3.Daemon集**
Daemon集(DaemonSet)适合于长期运行在后台的伺服类型的应用，例如对节点的日志采集或状态监控等后台支持服务。
Daemon集的应用会确保在指定类型的每个节点上都运行一个该应用的Pod，可能是集群中所有节点，也可能是指定标签的一类节点。
**4.任务和计划任务**
不同于长期运行的应用，任务(Job)代表批处理类型的应用。任务中应用完成某一类的处理即可退出，有头有尾。例如，计算Pi到多少位，可以指定若干个Pod成功完成计算，即算任务成功执行。
计划任务(CronJob)则可以在指定的时间自动执行，适合定期重复作业，例如打印报告。
**5.横向Pod扩展器**
横向Pod扩展器(Horizontal Pod Autoscaler，HPA)解决应用波动问题。类似云里面的自动扩展组，扩展器根据Pod的使用率（典型如CPU、内存等）自动调整一个部署中Pod的个数，以确保服务在不同压力情况下保证平滑的输出效果。
控制管理器会定期检查性能指标，在满足条件时触发横向伸缩。Kubernetes 1.6版本开始支持基于多个指标的伸缩。
**6.端点控制器**
端点控制器(endpoint controller)负责更新和维护Kubernetes集群中的端点列表。它监视服务和Pod资源。当添加、删除或更新服务或Pod时，它会选择与服务Pod条件（选择器）匹配的Pod及其IP和端口到Endpoint对象。删除服务时，控制器会删除该服务的依赖端点。
**7.持久卷控制器**
当用户创建一个PVC（Persistent Volume Claim，持久卷声明）时，Kubernetes必须找到一个合适的持久卷来满足这个请求，并将其绑定到这个声明上。当PVC被删除时，该卷将根据其回收策略解除绑定和回收。持久卷控制器(PersistentVolume Controller)负责执行此类任务。
### 25.3.5 其他抽象对象
**1.标签**
标签(Label)是一组键值对，用来标记所绑定对象（典型的就是Pod）的识别属性，进而可以分类，比如name=apache|nginx、type=web|db、release=alpha|beta|stable、tier=frontend|backend等。另外，Label键支持通过/来添加前缀，可以用来标注资源的组织名称等。一般地，前缀不能超过253个字符，键名不能超过63个字符。
标签所定义的属性是不唯一的，这意味着不同资源可能带有相同的标签键值对。这些属性可以将业务的相关信息绑定到对象上，用来对资源对象进行分类和选择过滤。
**2.注解**
注解(Annotation)与标签很相似，也是键值对，但并非用来标识对象，同时可以存储更多更复杂的信息。不同的是，注解并不是为了分类资源对象，而是为了给对象增加更丰富的描述信息。这些信息是任意的，数据量可以很大，可以包括各种结构化、非结构化的数据。
常见的注解包括时间戳、发行信息、开发者信息等，一般是为了方便用户查找相关线索。 
**3.选择器**
基于资源对象上绑定的标签信息，选择器(Selector)可以通过指定标签键值对来过滤出一组特定的资源对象。
选择器支持的语法包括基于等式(Equality-based)的和基于集合(Set-based)的。
基于等式的选择，即指定某个标签是否等于某个值，例如env=production或者tier!=frontend等。多个等式可以通过AND逻辑组合在一起。
基于集合的选择，即指定某个标签的值是否在某个集合内，例如envin(staging,production)。
**4.秘密数据**
秘密数据(Secret)资源用来保存一些敏感的数据，这些数据（例如密码）往往不希望对别的用户展示，但是在启动某个资源（例如Pod）的时候需要提供。通过把敏感数据放到Secret里面，用户只需要提供Secret的别名即可使用。例如，可以通过环境变量传递用户名和密码信息到一个Pod中。
首先，将用户名和密码使用base64进行编码：
![](./image/2026-12-13-00-38-43.png)
然后，编写一个Secret的对象模板，添加前面的base64编码数据：
![](./image/2026-12-13-02-50-21.png)
此时查看本地Pod，可以看到启动的两个Nginx容器正在运行中：
![](./image/2026-12-13-02-50-39.png)
删除部署：
![](./image/2026-12-13-02-50-52.png)
此时，再次查看本地的Pod，发现两个Nginx Pod已被删除：
![](./image/2026-12-13-02-51-08.png)
## 25.5 重要组件
如果现在从头设计一套容器集群管理平台，可能不同架构师会设计出不同的方案，但相信大部分设计都会涵盖以下几个关键方面：
❑ 平台应采用分布式架构，以保障其良好的可扩展性。
❑ 控制平面需要在逻辑上集中，而数据平面则需要在物理上分散。
❑ 必须存在一个资源调度系统，负责所有的资源调度任务，并且设计需要便于插拔。
❑ 资源对象应被进行抽象化处理，以确保所有资源都能实现高可用性。
从架构上看，Kubernetes集群(Cluster)也采用了典型的“主-从”架构，由一组Kubernetes组件管理的节点组成，这些节点为用户提供了一个容器资源池。一个集群由管理节点(Master)和工作节点(Node)组件构成。其中，管理节点负责控制，工作节点负责执行任务，它们通过各自的组件组合实现各自的功能。
管理节点负责协调集群中的管理活动，例如调度、监控、支持对资源的操作等，通过节点控制器来与工作节点交互。其中组件主要有kube-apiserver、Etcd、kube-scheduler、kube-controller-manager，以及Web界面、DNS、容器资源监控、集群日志等可选插件。
❑ kube-apiserver：Kubernetes系统的对外接口，提供RESTful API供客户端和其他组件调用，支持水平扩展。
❑ Etcd：作为数据库，存放所有集群状态和配置相关的数据。
❑ kube-scheduler：负责对资源进行调度，具体负责分配某个请求的Pod到某个节点上。
❑ kube-controller-manager：对不同资源的管理器，维护集群的状态，包括故障检测、自动扩展、滚动更新等。
❑ cloud-controller-manager：管理与云计算相关的控制逻辑，方便部署Kubernetes到特定的云服务提供商。
❑ Web界面插件：可选插件，自带的一套用来查看集群状态的Web界面。
❑ DNS插件：可选插件，记录启动的容器组和服务地址。Kubernetes中启动的容器会自动包括DNS插件服务。
❑ 容器资源监控插件：采集容器的运行状态，存储到集中的数据库中，提供界面供用户查询。
❑ 集群日志插件：保持所有容器的日志到集中式的日志仓库，用户可以进行搜索和查询。
这些组件可以任意部署在相同或者不同的机器上，只要通过标准的HTTP接口能够相互访问到即可，这意味着对Kubernetes的管理组件进行扩展将变得十分简单。工作节点是实际工作的计算实例。
工作节点可以是虚拟机或者物理机器，在创建Kubernetes集群的过程中，都要预装一些必要的软件来响应管理节点的管理。目前，工作节点上至少包括kubelet（与管理节点通信）​、kube-proxy（负责网络相关功能）和容器运行时。
❑ kubelet：节点上最主要的工作代理，汇报节点状态并实现容器组的生命周期管理。
❑ kube-proxy：代理对抽象的应用地址的访问，负责配置正确的服务发现和负载均衡转发规则（通常利用iptables规则）​。
❑ 容器运行时：本地的容器依赖，目前支持containerd、CRI-O等符合Kubernetes的容器运行时接口规范的实现。
❑ 辅助组件：可选，supervisord用来保持kubelet和Docker进程运行，fluentd用来转发日志等。
工作节点有几个重要的属性：地址(Address)信息、状态(Condition)信息、资源容量(Capacity)、节点信息(Info)。
地址信息包括：
❑ 主机名(HostName)：节点所在的系统的主机别名，基本不会用到。
❑ 外部地址(ExternalIP)：集群外部客户端可以通过该地址访问到节点。
❑ 内部地址(InternalIP)：集群内可访问的地址，外部往往无法通过该地址访问节点。
状态信息包括磁盘不足(OutOfDisk)、就绪(Ready)、空余内存过低(MemoryPressure)、空余磁盘过低(DiskPressure)等。资源容量包括常见操作系统资源，如CPU、内存、最多存放的Pod个数等。节点信息包括操作系统内核信息、Kubernetes版本信息、Docker引擎版本信息等，会被kubelet定期汇报。
下面分别介绍Kubernetes中核心管理组件的作用和基本用法。
**1.kube-apiserver**
作为REST API服务端，kube-apiserver接收来自客户端和其他组件的请求，更新Etcd中的数据，是响应对API资源操作的最前端组件。一般推荐部署多个kube-apiserver来提高可用性。
可以通过kube-apiserver-h命令查看服务端支持的参数选项，其中比较重要的配置选项包括：
❑ -advertise-address=：其他成员可以访问apiserver的地址，默认与-bind-address相同。
❑ -allow-privileged[=false]​：是否允许容器获取特权。
❑ -bind-address=0.0.0.0：提供服务的端口，包括-read-only-port和-secure-port ports，默认是0.0.0.0。
❑ -cert-dir="/var/run/kubernetes"：启用了TLS时的证书目录路径。
❑ -etcd-prefix="/registry"：Etcd中存储资源信息的路径前缀。
❑ -etcd-servers=[​]​：Etcd服务地址，与-etcd-config只能同时使用一个。
❑ -max-connection-bytes-per-sec=0：对连接进行限速。
❑ -max-requests-inflight=400：最大的正在处理的请求数，超过时则拒绝新到的请求。
❑ -profiling[=true]​：是否启用profiling功能，在host:port/debug/pprof/中显示调试信息。
❑ -secure-port=6443：安全端口，启用了TLS认证。
❑ -service-cluster-ip-range=：服务虚地址(Cluster IP)的网段，不要与物理地址冲突。
❑ -tls-cert-file=""：X·509证书文件。
❑ -tls-private-key-file=""：X·509私钥文件，需要与-tls-cert-file匹配。
❑ -watch-cache[=true]​：是否启用apiserver的监测缓存。
**2.Etcd**
Kubernetes依赖Etcd数据库服务来记录所有节点和资源的状态。可以说，Etcd是Kubernetes集群中最重要的组件。apiserver的大量功能都是通过与Etcd进行交互来实现的。
关于Etcd数据库，请参考第22章，在此不再赘述。
3.kube-scheduler
kube-scheduler负责具体的资源调度工作，对节点进行筛选和过滤。当资源请求被收到后，负责按照调度策略选择最合适的节点运行Pod。
kube-scheduler是以插件形式存在的，支持各种复杂的调度策略，确保Kubernetes集群服务的性能和高可用性。kube-scheduler在调度上考虑服务质量、软硬件限制、​（抗）亲和性(affinity)、局部性(locality)、工作负载交互等多个方面。
可以通过kube-scheduler-h命令查看支持的参数选项，其中比较重要的配置选项包括：
❑ -bind-address[=0.0.0.0]​：绑定的监听地址。
❑ -config=""：配置文件的路径。
❑ -kubeconfig=""：kubeconfig文件路径，包括Master位置和认证信息。
❑ -profiling[=true]​：是否启用profiling，监听在host:port/debug/pprof/。
❑ -secure-port[=10259]​：在指定端口上启用可以进行认证的HTTPS服务。
4.kube-controller-manager
提供控制器服务，监视集群的状态，一旦不满足状态则采取操作，让状态恢复正常，常见的控制器包括：
❑ 复制(replication)控制器：确保指定Pod同时存在指定数目的实例。
❑ 端点(endpoint)控制器：负责Endpoints对象的创建和更新。
❑ 命名空间(namespace)控制器：管理命名空间。
❑ 服务账户(serviceaccounts)控制器：管理提供给Pod的令牌信息，使其可以认证为服务账户。
可以通过kube-controller-manager-h命令查看支持的参数选项，其中比较重要的配置选项包括：
❑ -allocate-node-cidrs[=false]​：分配绑定到各个节点上的IP地址范围。
❑ -cluster-cidr=：Pod IP地址的CIDR范围。
❑ -cluster-name="kubernetes"：集群名称。
❑ -concurrent-endpoint-syncs=5：端点同步的并行操作数目，数目越多，性能越好，占用的CPU资源也越多。
❑ -concurrent-namespace-syncs=2：命名空间同步的并行操作数目，数目越多，性能越好，占用的CPU资源也越多。
❑ -concurrent-rc-syncs=5：复制控制器同步的并行操作数目，数目越多，性能越好，占用的CPU资源也越多。
❑ -concurrent-resource-quota-syncs=5：资源配额同步的并行操作数目，数目越多，性能越好，占用的CPU资源也越多。
❑ -kubeconfig=""：kubeconfig文件路径。
❑ -master=""：Kubernete API服务地址，如果在kubeconfig中给定，则覆盖掉。
❑ -node-monitor-period=5s：NodeController同步节点状态的时间间隔。
❑ -resource-quota-sync-period=10s：资源配额同步的时间间隔。
5.kubelet
kubelet是工作节点上最重要的工作程序，它负责具体执行任务，将给定的Pod运行在自己负责的节点上。
如果kubelet出现故障，则Kubernetes将认为该工作节点变得不可用。因此，在生产环节推荐对kubelet进程进行监控，并通过诸如supervisord这样的软件来及时重启有故障的进程。
另外，一般要通过-system-reserved和-kube-reserved参数为系统和Kubernetes组件预留出运行资源，避免耗尽后让节点挂掉。
可以通过kubelet-h命令查看支持的参数选项，其中比较重要的配置选项包括：
❑ -address[=0.0.0.0]​：绑定的监听地址。
❑ -bootstrap-kubeconfig=""：启动的配置文件路径，用户获取身份证书。
❑ -cert-dir="/var/run/kubernetes"：访问服务端时的TLS证书目录。
❑ -config=""：配置文件路径。
❑ -container-runtime-endpoint=""：远程运行时容器服务的访问地址。Linux支持UNIX域套接字，而Windows支持npipe和TCP端点，例如unix:///path/to/runtime.sock、npipe:////./pipe/runtime。
❑ -image-service-endpoint=""：获取镜像的服务地址。
❑ -kubeconfig="/var/lib/kubelet/kubeconfig"：kubeconfig配置文件路径。
❑ -node-ip=""：节点IP地址。
❑ -node-labels=""：给节点打上标签。
❑ -root-dir="/var/lib/kubelet"：kubelet管理文件目录。
6.kube-proxy
kube-proxy会监听每一个工作节点上，负责把对应服务端口来的通信映射给后端对应的Pod。简单的说，它既是一个NAT（支持TCP和UDP）​，同时也有负载均衡（目前仅支持TCP）功能。
例如，服务test-service定义服务端口为80，实际映射到Pod的8080端口上：
![](./image/2026-12-13-12-56-46.png)
此时，kube-proxy会自动配置本地的iptables规则，一旦有网包想访问服务的80端口，将到达的网包转发到某个绑定Pod的8080端口。从1.2.0版本开始，kube-proxy已经默认完全通过iptables来配置对应的NAT转发过程，自身不再参与转发过程，如图25-1所示。
kube-proxy默认采用轮询的负载均衡算法，并且支持亲和性。例如，如果配置service.spec.sessionAffinity为ClientIP，则同一个客户端发过来的多个请求会转发给同一个后端的Pod，保证了会话一致性。具体实现上，在早期版本中采用用户态的程序来转发，现在已经逐渐转换到基于Linux Iptables的更高效的转发机制。
可以通过kube-proxy-h命令查看支持的参数选项，其中比较重要的配置选项包括：
❑ -alsologtostderr[=false]​：将日志打印到文件的同时，打印到标准错误输出。
❑ -bind-address=0.0.0.0：服务监听地址。
![](./image/2026-12-13-12-57-29.png)
图25-1　kube-proxy工作原理

❑ -cleanup[=false]​：清除所有的iptables和ipvs规则，然后退出。
❑ -config=""：配置文件路径。
❑ -healthz-bind-address=0.0.0.0:10256：健康检查服务监听地址。
❑ -iptables-sync-period=30s：刷新iptables规则的最长时间。
❑ -kubeconfig=""：kubeconfig文件所在路径。
❑ -masquerade-all[=false]​：如果用纯iptables的转发，则对所有流量都做SNAT。
❑ -master=""：Kubernetes API服务地址。
❑ -proxy-mode=""：代理模式，Linux可以是iptables（默认）或ipvs。Windows仅支持kernelspace。如果配置文件由-config指定，则忽略此参数。
❑ -proxy-port-range=：工作节点上代理服务端口的范围，默认为所有。
## 25.6 使用kubectl
kubectl是Kubernetes自带的客户端，封装了对Kubernetes API的调用，可以用它来直接通过高级命令与Kubernetes集群进行便捷的交互。掌握了kubectl命令，就掌握了对Kubernetes集群进行使用和管理的绝大部分操作。
除了kubectl外，社区也提供了多种语言的客户端库，包括Go、Python、Java、JavaScript等，可以在github.com/kubernetes仓库下找到。
### 25.6.1 获取kubectl
kubectl源码位于https://github.com/kubernetes/kubernetes/tree/master/cmd/kubectl 。
用户也可以自行下载编译好的文件使用。例如下载最新稳定版本的kubectl，可以用下面的命令：
```shell
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
### 25.6.2 命令格式
kubectl支持一系列子命令，可以通过kubectl help[subcommand]命令查看命令格式和支持的子命令信息。使用命令的主要格式为：
```shell
kubectl [command] [TYPE] [NAME] [flags]
```
其中，command为要执行的操作，如get、describe、create、delete等，TYPE为资源类型，NAME为对象名称，flags为操作相关的参数。
目前支持的主要资源类型如表25-1所示。

表25-1　kubectl命令支持的资源类型
![](./image/2026-12-13-13-04-03.png)
![](./image/2026-12-13-13-04-21.png)
通过kubectl命令可以对这些资源进行生命周期管理，包括创建、删除、修改、查看等。

### 25.6.3 全局参数
全局参数主要是配置命令执行的环境信息，可以在执行具体的子命令使用。
❑ -as=''：用于此操作的模拟用户名。用户可以是命名空间中的普通用户或服务账户。
❑ -as-group=[​]​：用于此操作的模拟组，此标志可以重复以指定多个组。
❑ -as-uid=''：用于此操作的模拟UID。
❑ -cache-dir='/home/baohua/.kube/cache'：默认缓存目录。
❑ -certificate-authority=''：证书授权的证书文件路径。
❑ -client-certificate=''：客户端证书的路径。
❑ -match-server-version=false：要求服务器版本与客户端版本匹配。
❑ -n,-namespace=''：此CLI请求的命名空间范围（如果存在）​。
❑ -password=''：用于API服务器的基本认证的密码。
❑ -profile='none'：要捕获的配置文件的名称。可选项包括(none|cpu|heap|goroutine|threadcreate|block|mutex)。
❑ -profile-output='profile.pprof'：写入配置文件的文件名。
❑ -request-timeout='0'：在放弃单个服务器请求之前等待的时间长度，非零值应包含相应的时间单位（例如，1s，2m，3h）​，零值意味着不超时请求。
❑ -s,-server=''：Kubernetes API服务器的地址和端口。
❑ -tls-server-name=''：用于服务器证书验证的服务器名称。如果未提供，将使用用于联系服务器的主机名。
❑ -token=''：用于API服务器认证的Bearer token。
❑ -user=''：要使用的kubeconfig用户的名称。
❑ -username=''：用于API服务器的基本认证的用户名。
❑ -v,-v=0：日志级别详细程度的数字。
❑ -vmodule=：以pattern=N设置的逗号分隔的列表，用于文件过滤日志（仅适用于默认文本日志格式）​。
❑ -warnings-as-errors=false：将从服务器接收的警告视为错误，并以非零退出代码退出。
### 25.6.4 通用子命令
通用子命令用于进行一些常见的资源操作，包括create、delete、edit、explain、expose、get、run、set。
1.create
使用指定模板来创建一个资源。命令格式为：
```shell
kubectl create -f FILENAME [options]
```
支持的参数主要有：
❑ -edit=false：创建之前先编辑API资源。
❑ -f,-filename=[​]​：创建资源的模板文件所在的路径或URL。
❑ -o,-output=""：输出格式，包括JSON、YAML等。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -save-config=false：保存配置到指定对象的注释。
❑ -l,-selector=""：利用指定标签来选择对象。
❑ -validate='strict'：发送前对输入进行校验。
例如，创建一个test_pod.yml文件，内容为：
```YML
apiVersion: vl
kind: Pod
metadata:
    name:nginx
    labels:
        name:nginx
spec:
    containers:
    - name: nginx
        image:nginx
        ports:
        - containerPort:80
```
然后执行如下命令创建Pod资源：
```shell
kubectl create -f test_pod.yml
pods/nginx
```
注意，这里直接操作Pod仅为了演示命令，一般情况下推荐通过部署类型来操作Pod。
查看多出来一个新的Pod：
![](./image/2026-12-13-13-28-22.png)
**2.delete**
删除一个资源。命令格式为：
```shell
kubectl delete ([-f FILENAME] | [-k DIRECTORY] | TYPE [(NAME | -l label | --all)]) [options]
```
支持的参数主要有：
❑ -f,-filename=[​]​：删除资源的模板文件所在的路径或URL。
❑ -force=false：强制删除。
❑ -grace-period=-1：资源平缓终止的等待时间。
❑ -now=false：立刻向资源发出删除信号。
❑ -o,-output=""：指定输出模式。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -l,-selector=""：通过selector过滤资源。
❑ -timeout=0：等待超时，0表示从删除对象的大小来计算超时。
例如，删除刚创建的Pod：
```shell
kubectl delete -f test-pod.yml
cat pod.json | kubectl delete -f -
kubectl delete pods,services -l name=deeplearning # 删除指定标签的Pod和服务
kubectl delete pods --all # 删除所有Pod 类型资源
```
**3.edit**
调用本地编辑器，直接编辑API资源的定义。命令格式为：
```shell
kubectl edit (RESOURCE/NAME | -f FILENAME) [options]
```
支持的命令参数主要有：
❑ -f,-filename=[​]​：资源模板文件所在路径、目录或者URL。
❑ -o,-output="yaml"：输出资源格式，包括yaml|json。
❑ -output-patch=false：编辑后输出patch。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -save-config[=false]​：保存配置信息到资源注解中。
❑ -validate='strict'：发送指令前先进行校验。
❑ -windows-line-endings[=false]​：使用Windows格式的换行符。
**4.explain**
显示资源类型的说明文档，可以快速查看某个资源的解释。命令格式为：
```shell
kubectl explain RESOURCE [options]
```
支持的命令参数主要有：
❑ -api-version=""：使用指定的API版本。
❑ -output='plaintext'：指定输出格式。
❑ -recursive=false：打印子域内容。
**5.expose**
将给定的部署、副本控制器、Pod或者服务发布为外部可以访问的新服务。命令格式为：
```shell
kubectl expose (-f FILENAME | TYPE NAME)[--port=port][--protocol=TCP|UDP|SCTP][--target-port=number-or-name][--name=name][--external-ip=external-ip-of-service][--type-type][options]
```
支持的参数主要有：
❑ -overrides=""：覆盖生成对象的给定域。
❑ -port=""：服务端口。
❑ -protocol="TCP"：服务监听类型。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -save-config[=false]​：保持配置为服务的注解信息。
❑ -selector=""：标签选择器。
❑ -session-affinity=""：指定服务的会话的关联性，可以为None（简单轮换）或ClientIP（同一个客户端的请求分发到同一个后端）​。
❑ -target-port=""：Pod上的端口，不给定则默认与服务端口相同。
❑ -type="ClusterIP"：服务的类型，包括ClusterIP、NodePort、LoadBalancer或ExternalName。
例如，将某个Pod test-pod发布为监听在80端口的Web服务：
```shell
kubectl expose pod test-pod --port=80 --name=web
```
**6.get**
显示给定资源的信息。命令格式为：
```shell
Kubectl get [(-o|--output=)json|yaml|name|go-template|go-template-file|template|templatefile|jsonpath|jsonpath-as-json|jsonpath-file|custom-columns|custom-columns-file|wide](TYPE[.VERSION][.GROUP][NAME| -l label] | TYPE[.VERSION][.GROUP]/NAME...)[flags][options]
```
支持的参数主要包括：
❑ -f,-filename=[​]​：指定所获取资源对应文件的路径。
❑ -ignore-not-found=false：如果没找到，则忽略。
❑ -L,-label-columns=[​]​：通过标签来过滤显示的资源。
❑ -o,-output=""：输出信息的格式，包括json|yaml|template|templatefile|wide。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -l,-selector=""：通过selector来过滤输出。
❑ -show-labels=false：显示标签信息。
❑ -sort-by=""：指定用来排序的域。
❑ -t,-template=""：模板字符串或golang模板文件路径。
❑ -w,-watch=false：持续监测输出对象的变化。
例如，获取集群中节点的列表：
![](./image/2026-12-13-14-14-24.png)
获取集群中Pod的列表：
![](./image/2026-12-13-14-14-41.png)
**7.run**
运行容器（默认在后台）​，类似Docker的run-d命令。默认会自动创建一个部署或者任务来管理创建的容器。命令格式为：
```shell
kubectl run NAME --image=image [--env="key=value"][--port=port][--dry-run=server|client][--overrides=inline-json][--command] -- [COMMAND][args...][options]
```
支持的参数主要有：
❑ -attach[=false]​：是否挂载到运行后的Pod上。
❑ -command[=false]​：如果配置该选项，flag作为运行命令传给容器。
❑ -dry-run[=false]​：模拟运行过程，打印命令，但实际上不执行。
❑ -env=[​]​：传递给容器的环境变量。
❑ -expose=false：同时创建发布到外部的服务。
❑ -image=""：要运行的容器镜像名称。
❑ -image-pull-policy=""：镜像的获取策略。
❑ -l,-labels=""：设置Pod的标签。
❑ -leave-stdin-open[=false]​：保持标准输入挂载到Pod。
❑ -limits=""：容器的资源限制，例如'cpu=200m,memory=512Mi'。
❑ -no-headers[=false]​：输出不打印标题栏。
❑ -o,-output=""：输出格式，可以为json|yaml|wide|name|go-template=...|go-template-file=...|jsonpath=...|jsonpath-file=...。
❑ -pod-running-timeout=1m0s：等待Pod运行的最大时间。
❑ -port=''：容器声明开放的端口号。
❑ -q,-quiet=false：不显示提示信息。
❑ -restart="Always"：Pod的重启策略，可以为Always（默认值）​、OnFailure、Never。如果是Always，则自动创建一个部署来管理Pod，否则-replicas必须设为1。
❑ -rm=false：对挂载Pod，删除命令所创建的资源。
❑ -save-config=false：保存配置到注解中。
❑ -i,-stdin[=false]​：保持Pod中容器的标准输入处于打开状态。
❑ -template=""：使用的模板字符串或文件路径。
❑ -tty[=false]​：为Pod中的每一个容器分配一个TTY。
例如，启动Nginx Pod，并通过一个副本控制器来自动管理它，保证复制为2，可以使用以下命令： 
![](./image/2026-12-13-14-18-39.png)
此时，可以查看自动创建的副本控制器，保证始终有2个Nginx Pod在运行：
![](./image/2026-12-13-14-19-01.png)
8.set
设置指定对象的属性（包括环境、镜像、标签选择、服务账户等）​。命令格式为：
```shell
kubectl set SUBCOMMAND [options]
```
可选的子命令包括：
❑ env：更新Pod模板上的环境变量。
❑ image：更新Pod模板的镜像。
❑ resources：更新带有Pod模板的对象上的资源请求/限制。
❑ selector：设置资源上的选择器。
❑ serviceaccount：更新资源的服务账户。
❑ subject：在角色绑定或集群角色绑定中更新用户、组或服务账户。
例如，创建服务前设置标签为environment=qa：
```shell
kubectl create service clusterip exp-svc --clusterip = "None" -o yaml --dry-run | kubectl set selector --local -f - 'environment=qa' -o yaml | kubectl create -f -
```
### 25.6.5 部署命令
**1.rollout**
rollout用于对一个部署的滚动历史进行管理，命令格式为：
```shell
kubectl rollout SUBCOMMAND [options]
```
支持的子命令包括：
❑ history：查看rollout的历史记录。
❑ pause：标记给定资源为暂停状态。
❑ resume：继续部署一个暂停状态的资源。
❑ status：显示rollout的状态。
❑ undo：撤销，回到之前的rollout。
支持的参数主要有-f,-filename=[​]​，用于设置资源模板文件路径、目录或URL。
**2.scale**
scale用于对某个副本控制器、部署或任务的份数进行调整。命令格式为：
```shell
kubectl scale [--resource-version=version][--current-replicas=count] --replicas=COUNT [-f FILENAME | TYPE NAME][options]
```
支持的参数主要有：
❑ -current-replicas=-1：对当前的复制份数进行检查，匹配则执行scale命令。
❑ -f,-filename=[​]​：副本控制器的模板文件路径、目录或URL。
❑ -o,-output=""：输出格式。
❑ -record=false：记录操作到当前资源的注解中。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -replicas=0：新的份数，必备项。
❑ -resource-version=""：对当前的资源版本进行检查，匹配则执行scale命令。
❑ -l,-selector=""：指定过滤的标签选择器。
❑ -timeout=0s：命令执行超时时间。
**3.autoscale**
自动根据需求来扩展一个部署（或副本控制器）中的Pod数目。类似AWS中自动扩展组的概念。命令格式为：
```shell
kubectl autoscale (-f FILENAME | TYPE NAME | TYPE/NAME) [--min=MINPODS] --max=MAXPODS [--cpu-percent=CPU][options]
```
支持的参数主要有：
❑ -dry-run[=false]​：模拟运行，输出发送的指令等。
❑ -f,-filename=[​]​：操作资源的模板文件路径、目录或者URL。
❑ -max=-1：自动扩展Pod的上限值，为必备项。
❑ -min=-1：自动扩展Pod的下限值。
❑ -o,-output=""：输出格式，包括json|yaml|wide|name|go-template=...|go-template-file=...|jsonpath=...|jsonpath-file=...等。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -save-config[=false]​：保存配置信息到资源注解中。
❑ -template=""：模板文件路径。
### 25.6.6 集群管理命令
**1.cluster-info**
显示一个集群的信息，包括API服务端地址、启动的服务等，例如：
![](./image/2026-12-13-14-42-07.png)
**2.top**
显示指定节点或Pod的资源（如CPU、内存、存储等）使用情况，需要开启heapster支持。命令格式为：
```shell
kubectl top [flags][options]
```
例如，显示所有工作节点的资源使用情况，可以使用：
```shell
kubectl top node # 显示所有节点的情况
kubectl top pod pod1 #显示某个pod的情况
```
**3.cordon**
标记一个节点为不可调度状态。当节点出现故障时，可以避免向该节点调度资源。命令格式为：
```shell
kubectl cordon NODE [options]
```
支持的命令参数：
❑ -dry-run=false：打印要执行的命令，但并不真的执行。
❑ -l,-selector=""：指定匹配的标签选择器。
例如，让节点n1不可调度资源：
```shell
kubectl cordon n1
```
4.drain
将节点资源从节点上迁移出去（删除Pod，并不再调度资源到该节点）​。可以用于在对节点进行维护前让工作资源从节点上调度出去。命令格式为：
```shell
kubectl drain NODE [options]
```
支持的参数主要有：
❑ -delete-emptydir-data=false：是否删除空路径。
❑ -dry-run=false：打印要执行的命令，但并不真的执行。
❑ -force[=false]​：即便存在不被副本控制器、任务、Daemon集或状态集管理的Pod，仍然执行。
❑ -grace-period=-1：指定允许被删除Pod平缓退出的时间。
❑ -ignore-daemonsets[=false]​：忽略DaemonSet所管理的Pod。
❑ -l,-selector=""：指定匹配的标签选择器。
❑ -timeout=0s：指定超时时间。
例如，将某个节点n1强制标记为不再调度资源：
```shell
kubectl drain n1 --force
```
**5.uncordon**
恢复节点为可调度状态，此时可以为该节点分配工作负载。命令格式为：
```shell
kubectl uncordon NODE [options]
```
支持的命令参数包括：
❑ -dry-run=false：打印要执行的命令，但并不真的执行。
❑ -l,-selector=""：指定匹配的标签选择器。
例如，让节点n1恢复到可调度状态：
```shell
kubectl uncordon n1
```
6.taint
污点(taint)是Kubernetes 1.6开始引入的特性，包括一个键值对和对应的影响(key=value:effect)，表示某个节点已经带有了某个键值对（污点）​，因此Pod不再调度到该节点上，除非带有容忍(teleration)该污点标签的Pod。命令格式为：
```shell
kubectl taint NODE NAME KEY_1=VAL_1:TAINT_EFFECT_1 ... KEY_N=VAL_N:TAINT_EFFECT_N[options]
```
支持的命令参数包括：
❑ -all=false：选中集群中所有的节点。
❑ -dry-run=false：打印要执行的命令，但并不真的执行。
❑ -o,-output=""：指定输出格式，包括JSON、YAML等。
❑ -overwrite=false：允许污点定义被更新。
❑ -l,-selector=""：指定匹配的标签选择器。
❑ -validate='strict'：发送指令前先进行校验。
例如，标记节点n1带有污点key1=value1:NoSchedule：
```shell
kubectl taint nodes n1 key1=value1:NoSchedule
```
删除指定节点的键为key1的污点：
```shell
kubectl taint nodes foo key1-
```
### 25.6.7 诊断命令
**1.describe**
显示给定资源（组）的详细信息。命令格式为：
```shell
kubectl describe (-f FILENAME | TYPE [NAME_PREFIX | -l label] | TYPE/NAME) [options]
```
支持的参数主要有：
❑ -A,-all-namespaces=false：是否显示所有命名空间中的资源。
❑ -f,-filename=[​]​：指定包括资源定义的文件路径。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -l,-selector=""：通过selector来过滤输出。
❑ -show-events=true：是否显示相关的事件信息。
例如，仅显示带有name=myLabel标签的Pod：
```shell
kubectl describe po -l name=myLabel
```
**2.logs**
打印一个Pod中某个容器的日志信息（用docker logs命令输出信息）​。命令格式为：
```shell
kubectl logs [-f] [-p] (POD | TYPE/NAME) [-c CONTAINER] [options]
```
支持的参数主要有：
❑ -limit-bytes=0：限制返回日志的大小。
❑ -pod-running-timeout=20s：等待第一个Pod运行的超时。
❑ -p,-previous=false：输出此前（已停止）容器实例的信息。
❑ -l,-selector=""：指定匹配的标签选择器。
❑ -since=0s：只返回指定时间段之后的日志。
❑ -since-time=""：只返回指定时间之后的日志。
❑ -tail=-1：只返回最近的若干行日志。
❑ -timestamps=false：日志消息中带有时间戳信息。
例如，输出部署app中c1容器的日志信息：
```shell
kubectl logs deployment/app -c c1
```
**3.attach**
贴附到某个容器上，类似Docker的attach命令。命令格式为：
```shell
kubectl attach (POD | TYPE/NAME) [-c CONTAINER] [options]
```
支持的参数主要有：
❑ -c,-container=""：Pod中的容器名，忽略则默认为第一个。
❑ -pod-running-timeout=1m0s：等待第一个Pod运行的超时。
❑ -i,-stdin[=false]​：挂载当前的标准输入到容器。
❑ -t,-tty[=false]​：标准输入为TTY类型。
例如，挂载到Pod p1中的c1容器，可以使用：
```shell
kubectl attach p1 -c c1
```
4.exec
在给定的Pod中执行命令，类似Docker的exec指令。命令格式为：
```shell
kubectl exec (POD | TYPE/NAME) [-c CONTAINER] [flags] -- COMMAND [args...] [options]
```
支持的参数主要有：
❑ -c,-container="":Pod中执行命令的容器名称，默认会选取第一个。
❑ -f,-filename=[​]​：用来执行的文件。
❑ -pod-running-timeout=1m0s：等待至少一个Pod运行的时间。
❑ -i,-stdin[=false]​：将标准输入接通到容器。
❑ -t,-tty[=false]​：标准输入是TTY类型。
例如，在Nginx Pod中打开一个bash，可以使用：
```shell
kubectl exec -it nginx -- bash
```
**5.port-forward**
映射本地端口到Pod。命令格式为：
```shell
kubectl port-forward TYPE/NAME [options] [LOCAL_PORT:]REMOTE_PORT [...[LOCAL_PORT_N:]REMOTE_PORT_N]
```
支持的参数主要有：
❑ -address=[localhost]​：监听地址。
❑ -pod-running-timeout=1m0s：等待至少一个Pod运行的时间。
例如，映射本地端口8080到test_pod的80端口。
```shell
kubectl port-forward test_pod 8080:80
```
**6.proxy**
在本地创建一个访问Kubernetes API服务的代理。命令格式为：
```shell
kubectl proxy [--port=PORT] [--www=static-dir] [--www-prefix=prefix] [--api-prefix=prefix] [options]
```
支持的参数主要有：
❑ -accept-hosts="^localhost$,^127\.0\.0\.1$,^\[::1\]$"：允许访问的地址，采用正则表达式格式。
❑ -accept-paths="^/.＊"：允许访问的路径，采用正则表达式格式。
❑ -address="127.0.0.1"：要服务的IP地址。
❑ -api-prefix="/"：映射API到指定URL路径下。
❑ -disable-filter[=false]​：是否过滤请求，打开该选项将导致安全风险。
❑ -p,-port=8001：代理的监听端口，默认将随机选取。
❑ -reject-methods="POST,PUT,PATCH"：拒绝访问的HTTP方法。
❑ -reject-paths="^/api/./exec,^/api/./run,^/api/.＊/attach"：拒绝访问的路径。
❑ -u,-unix-socket=""：监听在指定的UNIX套接字上。
❑ -w,-www=""：在给定前缀路径下提供静态HTTP服务。
❑ -P,-www-prefix="/static/"：静态服务的资源所在的路径。
例如，代理Kubernetes API到本地的8001端口：
```shell
kubectl proxy --api-prefix=/
```
**7.cp**
在本地和指定容器之间复制文件，命令格式为：
```shell
kubectl cp <file-spec-src> <file-spec-dest> [options]
```
支持的命令参数包括：
❑ -c,-container=""：目标容器名称。如果忽略，则默认为Pod中第一个容器。
❑ -retries=0：重试次数。
例如，复制本地路径/tmp/test到Pod p1中的c1容器：
```shell
kubectl cp /tmp/test p1:/tmp/test -c c1
```
**8.auth**
此命令自1.8.0版本开始引入，用于查看认证信息，包括can-i、reconcile、whoami等子命令。前者用来查看是否允许执行某个操作；后者用来应用RBAC规则，自动计算出覆盖权限并添加遗漏规则。命令格式为：
```shell
kubectl auth [flags][options]
```
例如，查看是否允许创建Pod：
```shell
kubectl auth can-i create pods
```
### 25.6.8 高级命令
1.apply
应用配置到给定资源，资源如果不存在，则会自动创建，可以用来修改资源的信息。命令格式为：
```shell
kubectl apply (-f FILENAME | -k DIRECTORY) [options]
```
支持的参数主要有：
❑ -o,-output=""：输出模式，用来过滤输出信息等。
❑ -overwrite=false：自动尝试解决冲突，使用新的配置覆盖。
❑ -prune=false：删除掉配置中未出现的资源。
❑ -R,-recursive=false：递归地处理指定路径下的目录和文件。
❑ -validate='restrict'：确定执行命令前是否使用scheme对输入进行校验。
**2.patch**
更新一个资源的域信息，即给资源打补丁。命令格式为：
```shell
kubectl patch (-f FILENAME | TYPE NAME) [-p PATCH|--patch-file FILE] [options]
```
支持的参数主要有：
❑ -f,-filename=[​]​：指定资源描述文件的路径。
❑ -local=false：只作用到本地模板文件内容，不影响服务端的资源。
❑ -o,-output=""：指定输出格式，包括JSON、YAML等。
❑ -p,-patch=""：补丁内容。
❑ -R,-recursive=false：递归地处理指定路径下的目录和文件。
例如，用户可以修改一个节点的spec值：
```shell
kubectl patch node n1 -p '{"spec":{"unschedulable":true}}'
```
**3.replace**
替代/更新一个资源。命令格式为：
```shell
kubectl replace -f FILENAME [options]
```
支持的参数主要有：
❑ -f,-filename=[​]​：用来替代资源的模板文件所在的路径或URL。
❑ -force=false：强制删除并重建资源。
❑ -grace-period=-1：资源平缓终止的等待时间。
❑ -o,-output=""：指定输出格式，包括JSON、YAML等。
❑ -R,-recursive=false：递归地处理指定路径下的目录和文件。
❑ -save-config=false：保存配置到资源的注解中。
❑ -timeout=0s：操作的超时时间。
❑ -validate='restrict'：执行命令前是否使用scheme对输入进行校验。
例如，用户可以在修改test_pod.yml中的容器镜像后，用新的Pod替代原来Pod：
```shell
kubectl replace --force -f test_pod.yml
```
### 25.6.9 配置命令
**1.label**
更新一个资源的标签信息。命令格式为：
```shell
kubectl label [--overwrite](-f FILENAME | TYPE NAME) KEY_1=VAL_1 ... KEY_N=VAL_N [resource-version=version][options]
```
支持的参数主要有：
❑ -f,-filename=[​]​：操作资源的模板文件路径、目录或者URL。
❑ -list=false：输出是否打印标签域。
❑ -o,-output=""：输出格式，包括json|yaml|wide|name|go-template=...|go-template-file=...|jsonpath=...|jsonpath-file=...等。
❑ -overwrite[=false]​：是否允许覆盖已有标签的值。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -resource-version=""：检查资源版本信息是否匹配给定值，不匹配则拒绝修改。
❑ -l,-selector=""：标签选择器。
❑ -template=""：模板文件路径。
例如，为test_pod资源添加标签release=beta：
```shell
kubectl label -f test_pod.json release=beta
```
**2.annotate**
更新一个资源的注解信息。命令格式为：
```shell
kubectl annotate [--overwrite](-f FILENAME | TYPE NAME) KEY_1=VAL_1 ... KEY_N=VAL_N [resource-version=version][options]
```
支持的参数主要有：
❑ -f,-filename=[​]​：操作资源的模板文件路径、目录或者URL。
❑ -o,-output=""：输出格式，包括json|yaml|wide|name|go-template=...|go-template-file=...|jsonpath=...|jsonpath-file=...等。
❑ -overwrite[=false]​：是否允许覆盖已有标签的值。
❑ -R,-recursive=false：递归处理指定路径下的目录和文件。
❑ -l,-selector=""：标签选择器。
❑ -template=""：模板文件路径。
例如，更新一个Pod的注解信息：
```shell
kubectl annotate pods p1 description = 'webservice'
```
**3.completion**
输出指定Shell端的命令补全信息代码。命令格式为：
```shell
kubectl completion SHELL [options]
```
用户可以使用如下命令来获取Bash对kubectl命令的自动补全功能：
![](./image/2026-12-13-22-28-46.png)
### 25.6.10 其他命令
**1.api-versions**
显示支持的API版本信息。
**2.config**
修改kubeconfig文件。命令格式为：
```shell
kubectl config SUBCOMMAND [options]
```
支持的子命令包括：
❑ current-context：显示当前的上下文。
❑ delete-cluster：从kubeconfig删除集群的信息。
❑ delete-context：从kubeconfig删除上下文。
❑ delete-user：从kubeconfig删除指定的用户。
❑ get-clusters：显示kubeconfig中定义的集群信息。
❑ get-contexts：显示上下文信息。
❑ rename-context：重命名上下文。
❑ set：配置kubeconfig文件中的键值。
❑ set-cluster：配置一个集群的信息，若名字不存在则创建集群。
❑ set-context：配置上下文信息。
❑ set-credentials：配置kubeconfig文件中的用户认证信息。
❑ unset：取消kubeconfig文件中的键值。
❑ use-context：切换当前上下文到指定上下文。
❑ view：查看kubeconfig文件信息。
**3.plugin**
运行一个命令行插件。
**4.version**
打印客户端和服务端的版本信息。支持的参数主要有：
❑ -client[=false]​：是否仅显示客户端版本信息。
❑ -o,-output=''：指定输出格式，可以为JSON或YAML。
## 25.7 网络设计
网络对于集群来说是十分关键的功能。Kubernetes在设计上考虑了对网络的需求和模型设计，但自身并没有重新实现，而是可以另外嵌入现有的网络管理方案。
Kubernetes通过插件化的形式采用了AppC提出的CNI（ContainerNetworking Interface，容器网络接口）规范。所有支持Kubernetes的网络插件都要遵循该规范。CNI的模型十分简洁，每个Pod都分配到一个集群内可以互通的地址。Kubernetes只需要告诉插件把某个Pod挂载到某个网络，或者从某个网络卸载，其他工作都要由插件来完成。Kubernetes自身不需要了解网络的具体细节。
### 25.7.1 场景分析
对于Kubernetes集群来说，要考虑如下四种典型的通信场景：
❑ Pod内（容器之间）​：因为同一个Pod内的不同容器共享了网络命名空间，可以通过localhost直接通信，无须额外的支持。
❑ Pod之间：又分在同一个节点上和在不同节点上，前者通过本地网桥通信即可，后者需要在各自绑定的网桥之间打通。
❑ Pod和服务之间：因为服务是虚拟的ClusterIP，因此，需要在节点上配置代理机制（例如基于iptables）来映射到后端的Pod。
❑ 外部访问服务：要从外面访问服务，必须经过负载均衡器，通过外部可用的服务地址映射到内部的服务上。Kubernetes在网络设计上让Pod与传统的虚机表现一致，满足如下几点需求：
❑ 所有Pod之间可以通过地址直接通信，不使用NAT。❑ 所有节点上的应用与Pod之间，不使用NAT就可以互相通信。
❑ Pod自己看到的地址，与其他人访问自己使用的地址应该是一样的（即不要有NAT）​。
可以看到，这个设计理念与云平台里面的虚拟机网络十分类似，这意味着一些基于虚拟机云的项目可以很方便地迁移到Kubernetes平台上。
要实现这几点需求，可以有两种设计思路：直接路由和Overlay网络。这也是现在云计算领域常见的网络实现方式。
### 25.7.2 直接路由
这种思路最简单，将所有Pod当作虚拟机直接暴露在物理网络上，大家彼此地址可见，不能有地址冲突，不同子网之间通过路由机制进行三层转发。
此时，各个节点上会创建cbr0网桥，并且需要开启本地转发支持：
```shell
sysctl net.ipv4.ip_forward=1
```
另外，如果是Docker服务，还要配置Docker服务的默认网桥，并且取消Docker对iptables的自动修改：
```shell
DOCKER_OPTS="--bridge=cbr0 --iptables=false --ip-masq=false"
```
为了让Pod可以通过节点地址来访问外网（因为Pod的私有数据地址是无法路由到外部的）​，可以配置SNAT：
```shell
iptables -t nat -A POSTROUTING ! -d 10.0.0.0/8 -o eth0 -j MASQUERADE
```
这种实现的最大优势是简洁，可以直接复用底层的物理设备，但对外部路由的压力较大。目前，Google的GCE和微软的容器云都支持这种模式。
### 25.7.3 Overlay网络
Overlay网络要相对复杂一些，支持底层更灵活的转发。目前，Flannel、OpenVSwitch、Weave、Calico等一系列方案都能实现用Overlay网络来联通不同节点上的Pod。
以Flannel网络为例，提前为各个节点分配互不重合的子网，例如将完整的172.16.0.0/16私有网段划分为多个子网172.16.10.0/24、172.16.11.0/24……，各个节点上的Pod分配网络地址时只能从这个子网范围内分配，避免了地址的冲突，如图25-2所示。
所有Pod都挂载到docker0网桥上，网桥的内部接口(docker0)作为子网网关接口。同时，在各个节点上创建网络接口（如图25-2中的flannel.1）​，该接口分配子网的0号地址，负责处理往其他节点发送的网包。当docker0收到目标地址为其他节点上Pod的网包时，根据路由表会转到flannel.1接口，由flanneld进程进行封装，通过隧道发送到对应节点上进行解封装。
以左边节点为例，本地路由表为：
![](./image/2026-12-13-22-35-52.png)
![](./image/2026-12-13-22-36-01.png)
![](./image/2026-12-13-22-36-16.png)
图25-2　Kubernets使用Flannel网络

## 25.8 本章小结
本章介绍了Kubernetes系统的设计原理、核心概念、主要组件，以及一系列常见操作和网络模型等基础知识。借助这些理论知识，相信读者将能够对Kubernetes的功能形成直观理解，并能利用Kubernetes构建自己的容器云测试平台。
尽管Kubernetes并未直接引入PaaS或DevOps的理念，但其提供的资源抽象接口以及生命周期管理机制，使得用户可以便捷地进行二次开发，从而创建满足生产级别需求的应用系统。
事实上，Kubernetes系统本身便是一套分布式系统设计的卓越示例，它展示了如何精准地设计架构以满足具体的业务需求。鼓励感兴趣的读者进一步通过实践应用管理来加深理解，并参阅Kubernetes的实现代码，以深入探究更多技术细节。
