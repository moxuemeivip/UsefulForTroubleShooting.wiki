关于schedule refresh排查工具的文档功能参考:
[Troubleshoot scheduled refresh in Power BI Report Server](https://learn.microsoft.com/en-us/power-bi/report-server/scheduled-refresh-troubleshoot#tools-for-troubleshooting)

\PBIRS\LogFiles\RSPowerBI_*.log
ExecutionLog
SQL Server Profiler for localhost:5132

RSPowerBI_*.log 日志
在\Microsoft Power BI Report Server\PBIRS\LogFiles\RSPowerBI_*.log 日志文件中可以找到当天schedule refresh相关的日志:

![image](https://github.com/user-attachments/assets/6d438e50-076d-489f-9bb3-a4d5cfcecd1f)

![image](https://github.com/user-attachments/assets/e210a6b3-10db-4259-97c9-0de7389a74b1)

ExecutionLog
report server的SQL Database中的ExecutionLog包含针对模型的所有日志, 您可以查看与refresh相关的如下actions: 

![image](https://github.com/user-attachments/assets/c509e698-65e3-4f4c-9313-60d4f8865a48)

