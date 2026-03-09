### NWPU系统综合实验速通指南 西北工业大学计算机学院 MIT6.830
> 2026.3.9 首次发布
#### 工具使用
- opencode
- jdk
- ant
- nodejs
#### 前言

鉴于修这门课的同学大多都是大三下，大家都忙着在考研，实在没有太多时间来做这个系统综合实验，所以我写了这篇速通指南，帮助大家快速完成这个实验。这个指南不包含任何实验的原理和细节，只是一个利用AI快速完成实验的步骤指南，如果你想深入理解这个实验，建议你还是仔细阅读实验文档和相关资料。还是希望大家能够认真完成这个实验，毕竟这是一个非常有价值的实验，可以帮助你更好地理解数据库系统的原理和实现。并且张利军老师也是一个非常负责的老师，我从大一就上他的C语言课。

**如果大家觉得有用，欢迎给一个STAR**
**本指南内所有工具均免费开源，我会标注出对应的开源链接，请自备大模型api，也可以找我来买，这里我打一个广告20元RMB150刀GPT全系列额度需要的联系qq1257262610**

#### 环境配置（windows）

1. jdk安装
- 下载地址：[JDK 21](https://download.oracle.com/java/21/latest/jdk-21_windows-x64_bin.exe)
- 安装![alt text](image.png)
- 记住安装路径![alt text](image-1.png)
- 配置环境变量
  - 直接搜索环境变量![alt text](image-2.png)![alt text](image-3.png)
  - 在系统变量中找到Path，点击编辑，添加JDK的bin目录路径（例如：C:\Program Files\Java\jdk-21\bin）
  ![alt text](image-4.png)
  - 点击确定保存
2. ant安装
- 下载地址：[Apache Ant](https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.13-bin.zip)
- 解压到任意目录（例如：C:\apache-ant-1.10.13）
- 配置环境变量
  - 在系统变量中找到Path，点击编辑，添加Ant的bin目录路径（例如：C:\apache-ant-1.10.13\bin）
  ![alt text](image-5.png)
  - 点击确定保存
3. 验证安装
打开命令提示符，输入以下命令验证安装是否成功：
```bash
java -version
ant -version
```
如果显示了Java和Ant的版本信息，说明安装成功。
![alt text](image-6.png)
4. nodejs安装
- 下载地址：[Node.js](https://nodejs.org/en/download/)![alt text](image-7.png)
5. opencode安装
安装好nodejs后，打开命令提示符，输入以下命令安装opencode：
```bash
npm i -g opencode-ai
```
自行配置好大模型api，opencode支持多种大模型，具体配置方法可以参考opencode的官方文档。地址：[opencode官方文档](https://opencode.ai/docs/)
**API联系1257262610购买，足够优惠！！！，不止可以做本实验 GPT全系可购买**
6. MIT6.830系统综合实验代码下载
```
git clone https://github.com/MIT-DB-Class/simple-db-hw-2021.git
```
#### 实验方法
1. 打开命令提示符，进入实验代码目录
```bash
cd simple-db-hw-2021
```
2. 运行opencode
```bash
opencode
```
![alt text](image-8.png)
3. 对应头歌实验，输入提示词即可
![alt text](image-9.png)
复制全部题目要求
![alt text](image-10.png)
4. 等待opencode生成代码，将对应代码复制到对应题目中即可，opencode会自己生成并测试代码

#### API购买
**API联系1257262610购买，足够优惠！！！，不止可以做本实验 GPT全系可购买**