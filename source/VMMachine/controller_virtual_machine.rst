虚拟机-VirtualBox
===============================================

概述
------------------------------------------------------------

本手册介绍 FAIRINO SimMachine 虚拟机的安装与使用方法。

操作说明
------------------------------------------------------------

安装虚拟机软件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

手册以 VirtualBox 为例进行说明。

在浏览器中搜索 VirtualBox 官网，或直接访问 https://www.virtualbox.org/wiki/Downloads 下载安装包，下载后按默认配置安装即可。

本手册操作演示所用版本：Version 7.1.12。

.. image:: controller_virtual_machine/001.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-1 VirtualBox界面

启用虚拟机
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

导入镜像
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

1. 下载虚拟机镜像 FAIRINO_SimMachine.zip 并解压，例如解压至路径：D:\FAIRINO_SimMachine。
2. 打开 VirtualBox 软件，点击"注册"按钮，在弹出的窗口中虚拟电脑选择解压路径下 FAIRINO_SimMachine 文件夹中的 .vbox 格式文件，点击"打开"。路径，如图 2-2 所示。

.. image:: controller_virtual_machine/002.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-2 选择虚拟机

.. note:: 注意： 若解压后的文件夹中未找到 .vbox 格式文件，请跳转章节"手动创建虚拟机"的方法导入镜像。

3. 选中 FAIRINO_SimMachine 虚拟机，点击"启动"按钮，打开虚拟机，如图 2-3 所示。

.. image:: controller_virtual_machine/003.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-3 虚拟机界面

访问WebApp
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

**方式1**：在 Windows 中访问 WebApp

1. 双击桌面上的 get_ip 应用，窗口中会自动显示虚拟机的 IP 地址。

.. image:: controller_virtual_machine/004.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-4 get_ip界面

.. note:: 注意：若获取失败，可右键桌面打开“Open Terminal Here”，输入ifconfig，回车，如图得到虚拟机的IP为“192.168.56.101”。

.. image:: controller_virtual_machine/005.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-5 终端获取IP界面

2. 获取 IP 后，在 Windows 浏览器中直接访问该 IP，如“192.168.56.101”，即可进入 WebApp。

.. image:: controller_virtual_machine/006.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-6 访问虚拟机IP进入WebApp界面

**方式2**：在虚拟机中直接访问

双击桌面上的 Web Browser 应用，浏览器会自动访问并跳转至 WebApp。若电脑或虚拟机的硬件配置较低，出现画面卡顿，建议使用方式一访问。

.. image:: controller_virtual_machine/007.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-7 虚拟机中直接访问WebApp界面

手动创建虚拟机（备用方案）
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

1. 若已通过 2.2.1 节成功启用镜像并访问 WebApp，可忽略本节。

2. 打开 VirtualBox，点击"新建"按钮，弹出新建虚拟机窗口。

虚拟机名称填写 FAIRINO_SimMachine；文件夹可选择镜像解压路径 D:\FAIRINO_SimMachine；虚拟光盘选择"未指定"；类型选择 Linux，Subtype 选择 Oracle Linux，版本选择 Oracle Linux (64-bit)。

.. image:: controller_virtual_machine/008.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-8 新建虚拟机配置

3. 进入"虚拟硬盘"页面，选择"使用已有的虚拟硬盘文件"，点击"浏览"按钮。

.. image:: controller_virtual_machine/009.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-9 新建虚拟机配置

4. 在虚拟硬盘选择窗口中点击"注册"按钮，选择解压路径下后缀为 .vmdk 的文件，确认后点击"选择"。

.. image:: controller_virtual_machine/010.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-10 新建虚拟机配置

5. 点击"完成"，虚拟机创建完毕，回到软件主界面。
6. 选中刚创建的虚拟机，在右侧设置栏中将显示控制器设为 "VBoxVGA"，网络设置为"仅主机（Host-Only）网络"。

.. image:: controller_virtual_machine/011.png
   :width: 6in
   :align: center

.. centered:: 图表 1.2-11 配置显示控制器及网络

7. 点击"启动"，运行 FAIRINO SimMachine 镜像。
8. 启动完成后，参考 2.2.2 节"访问 WebApp"使用。   