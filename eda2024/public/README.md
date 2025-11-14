# 超大规模版图图形匹配算法测试用例使用说明

## 相关文件介绍

比赛测试用例所有文件均位于/home/public/目录下

1. ./small文件夹：以txt格式提供了pattern文件、版图文件和匹配结果文件。该case图形数量较少用于快速验证正确性。


2. ./large文件夹：以txt格式提供了pattern文件、版图文件和匹配结果文件。该case图形数量较多用于性能调优。


4. ./check_script文件夹提供了帮助大家快速比较结果和答案的脚本，具体使用方法见./check_script/README.md文件。


5. ==注意==: 本赛题鼓励选手们使用C++作为主要编程语言来解决问题。为了选手们能够更好地采用较新的C++标准，本服务器提供了编译好的gcc9.5/gcc13.2两个较新版本的编译器以供选择，需要使用高版本的gcc/g++的同学可以修改/home/edaxxx/.bashrc文件，添加以下内容：

gcc13.2:

```
export PATH="/usr/local/gcc-13.2.0/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/gcc-13.2.0/lib:$LD_LIBRARY_PATH"
export LD_LIBRARY_PATH="/usr/local/gcc-13.2.0/lib64:$LD_LIBRARY_PATH"
```
或者gcc10.3
```
export PATH="/usr/local/gcc-9.5.0/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/gcc-9.5.0/lib:$LD_LIBRARY_PATH"
export LD_LIBRARY_PATH="/usr/local/gcc-9.5.0/lib64:$LD_LIBRARY_PATH"
```
随后执行
```bash
source ~/.bashrc
```
即可切换到该版本。        
