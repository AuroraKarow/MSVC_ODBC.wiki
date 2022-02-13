# 欢迎使用MSVC_ODBC Welcome to the MSVC_ODBC wiki!

在这个仓库，你可以使用C++去操作SQL Server（MSSQL）数据库。<br> In this repository, you can operate the SQL Server (MSSQL) database by C++.

## 结构 Structure `result_set`

用于返回执行查询语句后查询的结果集。如果执行的是命令语句，那么结果集为空。一般不进行构造。<br> Use to return the result set after executed the query instruction. If the command instruction is executed, the result set is blank. Generally not constructed.

## 结构 Structure `db_info`

声明并存储数据库数据源，数据库用户和密码。无法派生。登入令牌。<br> Declare and store database data source, user and password. Unable to derive. ID card.

<b>函数 Function</b> `db_info`

* <b>初始化登录令牌 ID card Initialization</b><br>
`std::wstring` `_data_src`<br>
数据源名称，宽体字符<br>
Data source name, wide character<br>
`std::wstring` `_user`<br>
数据库用户，宽体字符<br>
Database user name, wide character<br>
`std::wstring` `_password`<br>
数据库用户密码，宽体字符<br>
Database user password, wide character<br>

* <b>常规初始化登录令牌 ID card Initialization normally</b><br>
`std::string` `_data_src`<br>
数据源名称 Data source name<br>
`std::string` `_user`<br>
数据库用户 Database user name<br>
`std::string` `_password`<br>
数据库用户密码 Database user password<br>

## 命令 Instruction `SQLTOOL_STARTUP`

启动SQL环境。<br> SQL environment startup.

`db_info` `DB_INFO`<br> 登入令牌 Login ID card

## 命令 Instruction `SQLTOOL_BUF_LEN`

设定SQL缓存长度，一般为128。<br> Set buffer length, 128 generally.

`long` `LEN`<br> 长度数值 Length value

## 命令 Instruction `SQLTOOL_GO`

执行SQL命令。<br> Execute SQL instruction.

`std::string std::wstring` `INST`<br>命令字符串 Instruction string<br>

## 命令 Instruction `SQLTOOL_SHUTDOWN`

关闭SQL环境。<br> SQL environment shutdown.