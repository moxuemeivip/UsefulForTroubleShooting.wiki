关于schedule refresh排查工具的文档功能参考:
[Troubleshoot scheduled refresh in Power BI Report Server](https://learn.microsoft.com/en-us/power-bi/report-server/scheduled-refresh-troubleshoot#tools-for-troubleshooting)

* \PBIRS\LogFiles\RSPowerBI_*.log
* ExecutionLog
* SQL Server Profiler for localhost:5132

# RSPowerBI_*.log 日志

在\Microsoft Power BI Report Server\PBIRS\LogFiles\RSPowerBI_*.log 日志文件中可以找到当天schedule refresh相关的日志:

![image](https://github.com/user-attachments/assets/6d438e50-076d-489f-9bb3-a4d5cfcecd1f)

![image](https://github.com/user-attachments/assets/e210a6b3-10db-4259-97c9-0de7389a74b1)

# ExecutionLog
report server的SQL Database中的ExecutionLog包含针对模型的所有日志, 可以查看与refresh相关的如下actions: 

![image](https://github.com/user-attachments/assets/c509e698-65e3-4f4c-9313-60d4f8865a48)

Sample query:
SELECT InstanceName,ItemPath,ExecutionId,ItemAction,TimeStart,TimeEnd,TimeDataRetrieval,TimeProcessing,TimeRendering,Status,ByteCount,AdditionalInfo
FROM ExecutionLog3
WHERE 
  ItemPath = '/PBIXReports/OPSQL-HR' 
  AND RequestType = 'Refresh Cache' 
  AND [FORMAT]='DataModel'
  AND TimeStart >= DATEADD(DAY, -1, GETDATE())
order by TimeStart asc

![image](https://github.com/user-attachments/assets/4f450a69-4f9c-402e-9278-3df206b7d814)



# AS engine SQL Profiler log

可以使用SQL Profiler 通过链接localhost:5132到AS engine, 查看engine更具体的步骤的性能:

![image](https://github.com/user-attachments/assets/29b61487-4fba-4ba1-9c8d-314b0ce2d6f7)

可以查看到整个refresh command的执行时间, 以及里面的每个table partition的处理时间, 针对每个partition还有更具体的query execution, read data, compress data等过程的花费时间.

![image](https://github.com/user-attachments/assets/ef192279-2db2-4874-a43a-7fb6e42ea7f0)

![image](https://github.com/user-attachments/assets/4eac9180-fc4d-42da-8202-e128aab9bb66)

![image](https://github.com/user-attachments/assets/c2e33393-6419-42a4-b1b9-e8483ced65ea)

![image](https://github.com/user-attachments/assets/529000ce-7d8b-413a-9fbe-c0c23f221881)

![image](https://github.com/user-attachments/assets/20ee1802-1914-4d6a-a762-c4fc241e1251)


使用SQL Profiler通过连接localhost:5132抓取AS engine更具体的处理日志,可以选择如下的event(Command Events, Errors and Warnings, Progress Reports, Session Events):

![image](https://github.com/user-attachments/assets/b37b6ffe-e640-49e8-b025-dc3ea35799d5)

![image](https://github.com/user-attachments/assets/1dc1bdeb-dc9b-407a-969b-042bfe336929)

![image](https://github.com/user-attachments/assets/22de5d56-884f-48eb-86d0-6c6a6698c1d1)


[Monitor Analysis Services with SQL Server Profiler](https://learn.microsoft.com/en-us/analysis-services/instances/use-sql-server-profiler-to-monitor-analysis-services?view=asallproducts-allversions)


# GET /CacheRefreshPlans({Id})/History API只能取得最多10筆的記錄. 若需要全部的記錄, 建議ExecutionLog和RSPowerBI_<ErrorDate>.log日誌中尋找. 
# 关于失败的error message, 可以在RSPowerBI_xxx.log中看到具体的错误信息.

如下面的session ID: c0ac8c6b-f1b2-4a00-bd0d-16fad8fb4293在日志中的信息:

## API中的一条错误记录如下:

![image](https://github.com/user-attachments/assets/73619316-b5b8-4453-a610-4c56c0337e9e)


## ExecutionLog能找到status为非rsSuccess的DataRefresh记录:

![image](https://github.com/user-attachments/assets/433e1e80-9034-4ea0-bb0e-a376bb965b0a)


## RSPowerBI_<ErrorDate>.log中有如下的Error Processing Data Model Refresh日志:

![image](https://github.com/user-attachments/assets/592712a3-e115-4c25-85fa-7eda2cd639c3)














