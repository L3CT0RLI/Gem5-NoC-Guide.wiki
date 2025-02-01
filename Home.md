# 前言
本repo存在的目的是记录本人学习Gem5仿真框架，并且记录过程中的经验，以供分享学习，如需转载请注明作者github地址，谢谢！
## 环境配置
安装过程中一定要注意gem5对应版本对特定版本gcc和python的依赖！

安装过程中一定要注意gem5对应版本对特定版本gcc和python的依赖！

安装过程中一定要注意gem5对应版本对特定版本gcc和python的依赖！

本人使用的环境是ubuntu-22.04.5-desktop-amd64虚拟机，使用的gem5版本是gem5-21.2.1.1,亲测可用

首先去gem5官网下载gem5安装包：[https://github.com/gem5/gem5/releases](https://github.com/gem5/gem5/releases)，我是直接在虚拟机里下载的。

然后将安装包直接解压，在terminal里cd到安装包内路径，首先进行gem5依赖环境的安装：

`sudo apt install build-essential git m4 scons zlib1g zlib1g-dev     libprotobuf-dev protobuf-compiler libprotoc-dev libgoogle-perftools-dev     python3-dev libboost-all-dev pkg-config python3-tk`

然后使用scons来构建gem5仿真器，它会对安装包路径内SConstruct文件进行读取，构建gem5仿真程序：

`scons build/NULL/gem5.opt -j14`

此处的-j14指明编译过程中想利用的CPU核心数，用户根据自己电脑进行选择，如果想用8个核心，就 -j8
然后会编译一段时间，时间长短取决于你电脑性能 :-) 

经过等待，如果你的termnal上没有error出现并且显示：

`scons: done building targets`

基本就是编译成功了。然后开始跑一下Gem5试试，本人在进行NoC学习，所以调用Gem5内部的NoC仿真器：

`../build/NULL/gem5.opt  --debug-flag=RubyNetwork ../configs/example/garnet_synth_traffic.py  \
        --num-cpus=16 \
        --num-dirs=16 \
        --network=garnet \
        --topology=Mesh_XY \
        --mesh-rows=4  \
        --sim-cycles=2000 \
        --synthetic=uniform_random \
        --injectionrate=0.02\
        --inj-vnet=0\ `

这是一个对16节点的NoC的流量仿真，如果terminal上显示：

`Exiting @ tick 2000 because Network Tester completed simCycles`

就说明NoC仿真跑起来了。下一节我们开始讲解仿真指令里各个参数。

