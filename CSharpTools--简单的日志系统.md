
>>此分享内容，仅仅为本人个人理解，仅供参考

# 浅谈程序日志
日志，记录系统运行情况的一个文本。没错，就是一个文本，可以以txt为后缀结尾，通常情况下以.log为后缀。通常一个公司不只有一个业务系统，因此，日志文件又通常以**系统名称+日期**的格式命名。甚至有些日志系统以xml的文档形式存储（如windows的内部日志）。
日志可以帮助开发人员和运维人员快速定位问题，同时观察系统运行的情况，耗时。
如下是一个示例：

![在这里插入图片描述](https://img-blog.csdnimg.cn/20210227095635177.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3JlZFJudA==,size_16,color_FFFFFF,t_70)
通常系统的根目录都有一个log名的文件夹（目录），用于存放产生的日志，便于管理。
# 日志系统的基本组成
### 日志文件
日志文件，即产生的日志文本，通常以.log后缀的格式存放。
#### 日志存放路径
即在哪找到日志文件，通常以文件夹的形式体现。通常存在根目录，也可以在系统中让用户选择日志存放的地方。如下图，navicat就让我们自己选择日志的存放地址：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20210227100313257.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3JlZFJudA==,size_16,color_FFFFFF,t_70)
### 日志等级
日志虽可以跟踪系统的运行情况，但是如果日志打的过于详细，会导致日志文件过大占用过多的内存（尤其是在循环中记录日志）。处理定期清理日志，还应该做好日志的等级分类。通常我们分为以下几个等级：
- 错误（error）：即程序运行出错时记录错误信息。通常为程序逻辑错误或者catch到的异常。
- 信息（infor）：即程序运行时产生的一些信息。
- 追踪（track）：顾名思义，跟踪程序的详细运行情况，通常用于记录程序进入了哪个函数，执行了哪些方法，产生了哪些数据。
- 调试（debug）：调试，常用于记录系统的运行路径。

日志等级可以根据实际需求进行调整。通常稳定的程序运行不需要具体的日志，但当系统出问题时，需要详细的日志提供信息时，就可以通过提高日志的等级来达到此目的。
一份简单版的日志示例如下：
![在这里插入图片描述](https://img-blog.csdnimg.cn/20210227130737447.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3JlZFJudA==,size_16,color_FFFFFF,t_70)
### 日志系统基本原理
基本原理为：在某个指定的路径，创建一个文件夹（通常以LOG命名），在此路径中新建一个文本，用于存放日志内容（通常后缀为.log）。当程序调用日志方法的时候，往文本追加日志内容。
#### 关键代码
1. 接口信息
```csharp
interface LogIntf
    {
        void AddError(string content, string ProcedureName);
        void AddTrack(string content, string ProcedureName);
        void AddInfo(string content, string ProcedureName);
        void AddDebug(string content, string ProcedureName);

    }
```
2. 追加文本
```csharp
public void AddTextToFile(string ProcedureName, string Text, LoggerType LogType)
        {
            int ProcessID;//无符号整型
            string fText;
            string fLocFileName;
            string fSource;
            try
            {
                ProcessID = Process.GetCurrentProcess().Id;
                fSource = ProcedureName;
                fLocFileName = FLogFileName;
                //枚举类转int，可加int直接转
                //下面的排列决定格式化输出的日志顺序
                fText = string.Format(sAppLogFormat, System.DateTime.Now, ProcessID, STR_EVENT_TYPE[(int)LogType], Text+" ", fSource);
                try
                {
                    FLock.WaitOne();//进入临界区域
                    File.AppendAllText(fLocFileName, fText + "\r\n"); //追加文本,并换行
                }
                finally
                {
                    FLock.ReleaseMutex();//离开临界区
                }
            }
            catch (Exception err)
            {
                File.AppendAllText(FLogFileName, "错误：写入日志时发生异常：" + err.Message + "\r\n");//可在日志中查看抛出的异常
                throw;//抛出异常
            }
        }

```
3. 日志等级
```csharp
public void AddError(string ProcedureName, string content)
        {
            if (Level >= 1)
            {
                AddLog(content, ProcedureName, LoggerType.logError);
            }
        }
```
完整代码见仓库。