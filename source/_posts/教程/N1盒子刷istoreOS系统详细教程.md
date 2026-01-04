---
title: N1盒子刷iStoreOS系统详细教程
tags: [路由器, N1盒子, 刷机, iStoreOS, OpenWrt, 旁路由]
categories: [教程]
poster:
  topic: N1盒子刷iStoreOS系统详细教程
  headline: 手把手教你用U盘/线刷两种方式安装iStoreOS
  caption: 包含详细步骤、常见问题及救砖方案
  color: 
date: 2025-12-23
description: 本教程详细介绍了斐讯N1盒子刷入iStoreOS系统的完整流程，涵盖U盘启动和USB_Burning_Tool线刷两种方法。包括准备工作、降级步骤、系统安装、常见问题解决方案以及变砖救砖指南，适合新手和进阶用户参考。
cover: https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766501031613-MVIMG_20251223_223647.jpg
banner: 
---

## 一、准备工作

### 硬件设备

- **斐讯N1盒子**（核心设备）
     ![MVIMG_20251223_223647.jpg|300](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766501031613-MVIMG_20251223_223647.jpg?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766501035;1922021035&q-key-time=1766501035;1922021035&q-header-list=host&q-url-param-list=&q-signature=2c79c76981e1641607b3b8c976b346014610783c&response-content-disposition=inline)
    
- **U盘**（容量≥8GB，建议准备2个备用）
- **双公头USB线**（用于线刷，建议USB2.0协议）
    ![MVIMG_20251223_224637.jpg|300](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766501240038-MVIMG_20251223_224637.jpg?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766501243;1922021243&q-key-time=1766501243;1922021243&q-header-list=host&q-url-param-list=&q-signature=1e0e79e959a46007a804ea723768187645e88e02&response-content-disposition=inline)
- **电源适配器**（推荐12V/1A或12V/2A）
    
- **网线**（千兆或百兆均可）
    
- **计算机**（推荐Windows系统）
    
- **HDMI显示器**（调试用）
    
- **USB鼠标/键盘**（操作用）
    

### 软件工具

- [**USB_Burning_Tool**](https://www.znds.com/tv-1201239-1-1.html)：晶晨线刷工具
    
- [**balenaEtcher**](https://etcher.balena.io/)：镜像烧录工具
    
- [**降级工具包**](https://pan.baidu.com/s/1gefpewR1Fauxi5I91p0EJg?pwd=ahs3)：用于N1系统降级
    
- [**iStoreOS固件**]([https://fw.koolcenter.com/iStoreOS/alpha/n1/)
    

## 二、系统降级（如需要）

如果N1盒子是原厂系统且版本高于2.19，需要先降级：

1. 连接HDMI显示器，查看当前固件版本
    
2. 连续点击4次固件版本，开启ADB调试
    
3. 记下N1的IP地址
    
4. 运行降级工具包中的run.bat
    
5. 输入数字"2"选择N1降级
    
6. 输入N1的IP地址，等待降级完成
    

## 三、制作启动U盘

1. 下载iStoreOS固件（注意不要解压镜像包）
    
2. 打开balenaEtcher，选择下载的固件
    
3. 选择目标U盘（会格式化，提前备份数据）
    ![image.png](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766501771883-image.png?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766501772;1922021772&q-key-time=1766501772;1922021772&q-header-list=host&q-url-param-list=&q-signature=b509898f11722d341b00d709d2beb881eac867ba&response-content-disposition=inline)
4. 点击"现在烧录"，等待完成
    ![image.png](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766501794659-image.png?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766501794;1922021794&q-key-time=1766501794;1922021794&q-header-list=host&q-url-param-list=&q-signature=ac4ecfe15c84e5fe57ca53aa46d138a4fd0397ee&response-content-disposition=inline)


## 四、刷入系统

1. U盘启动iStoreOS, 登录istoreos系统后台,输入默认密码(password)
2. ip地址可通过
	- 路由器管理员后台
	  ![image.png](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766502799597-image.png?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766502799;1922022799&q-key-time=1766502799;1922022799&q-header-list=host&q-url-param-list=&q-signature=13505d14ccca3d4d13c248e436d1a2bf462e3b9d&response-content-disposition=inline)
	- Advanced IP Scanner(PC端)
	 ![image.png](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766502562054-image.png?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766502561;1922022561&q-key-time=1766502561;1922022561&q-header-list=host&q-url-param-list=&q-signature=710c1c72ed9a68324f77c4d837012d9f6939e4dd&response-content-disposition=inline)
	 - WIFIman(手机端)
	  ![Screenshot_2025-12-23-23-10-19-594_com.ubnt.usurvey.jpg|500](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766502707096-Screenshot_2025-12-23-23-10-19-594_com.ubnt.usurvey.jpg?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766502707;1922022707&q-key-time=1766502707;1922022707&q-header-list=host&q-url-param-list=&q-signature=29970dbef8d745e5764975680dd038b793f11639&response-content-disposition=inline)
    ![image.png](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766502227525-image.png?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766502229;1922022229&q-key-time=1766502229;1922022229&q-header-list=host&q-url-param-list=&q-signature=27b5c2f0c9ed08deb65f08939719f9f950e4781d&response-content-disposition=inline)
	
3. 执行下面命令: install-to-emmc.sh
	 ![image.png](https://alander-1373233303.cos.ap-nanjing.myqcloud.com/Obsidian/2025/12/23/1766502995811-image.png?q-sign-algorithm=sha1&q-ak=AKID7vdnncGi076vXx98uTs77xb3JOI2czCD&q-sign-time=1766503008;1922023008&q-key-time=1766503008;1922023008&q-header-list=host&q-url-param-list=&q-signature=51b4e189beb51a50e1587456224eca2d4891f4bb&response-content-disposition=inline)
	
4. 断电、拔U盘、重新插电启动
    


## 五、刷电视盒子[刷机+救砖详细教程](https://www.znds.com/tv-1178861-1-1.html)

### 方法一：正常线刷（推荐）

1. **安装驱动**：安装USB_Burning_Tool时，会弹出驱动安装窗口，选择"始终安装驱动程序软件"
    
2. **导入固件**：
    
    - 打开USB_Burning_Tool
        
    - 点击"文件"→"导入烧录包"
        
    - 选择iStoreOS固件文件
        
    
3. **配置刷机选项**：
    
    - **取消勾选**"擦除flash"和"擦除bootloader"（重要！）
        
    - 其他选项保持默认
        
    
4. **连接设备**：
    
    - 双公头USB线连接电脑和N1（靠近HDMI的USB口）
        
    - 先连接USB线，再接通电源
        
    
5. **开始刷机**：
    
    - 点击"开始"按钮
        
    - 等待进度条达到100%，显示"烧录成功"
        
    - 点击"停止"，断开USB线和电源
        
    

### 方法二：短接强制刷机（设备无法识别时）

如果正常方式无法识别设备，需要拆机短接：

1. **拆机**：
    
    - 撕开底部四个防滑垫
        
    - 拧下四颗T4螺丝
        
    - 撬开底壳（注意不要翘顶壳）
        
    
2. **找到短接点**：
    
    - 主板上标注的两个触点（通常靠近HDMI接口）
        
    - 可用镊子、回形针等金属物品短接
        
    
3. **短接刷机**：
    
    - 双公头USB线连接电脑和N1
        
    - 短接主板上的两个触点
        
    - 接通电源（保持短接）
        
    - 听到电脑识别声音后松开短接
        
    
4. **刷入固件**：
    
    - USB_Burning_Tool识别设备后开始刷机
        
    - 等待进度完成
        
    


## 六、注意事项

1. 建议先备份重要数据
    
2. 刷机过程中不要断电
    
3. 如遇问题，可参考B站或恩山论坛的救砖教程
    
4. N1功耗仅3W左右，适合7x24小时运行
    

**刷机有风险，操作需谨慎！建议新手在有人指导的情况下进行。**