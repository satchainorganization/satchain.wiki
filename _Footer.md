
单位
北京信成未来科技有限公司
部门
产品部
版本
V1.3
文档编号
S-PD-20190513010101
密级
秘密





卫星运管系统API文档

编写：

校对：

审核：

批准：


编制时间：     2019年4月18




变更履历
版本
日期
变更位置
变更理由/变更内容
变更人
备注
1.0
2019-3-1

创建


1.1
2019-4-19

添加接口
王凯岗

1.2
2019-4-30
第三章
新增监控器功能的四个接口
王凯岗

1.3
2019-5-14
3.10、3.14
接口修改
王凯岗






































		目录
1文档说明	1
1.1编制说明	1
1.2使用范围	1
1.3术语	1
2.接口概述	1
2.1总则	1
2.2接口设计目的	2
2.3接口设计原则	2
2.4报文约定	2
3．接口规范	2
3.1 login登录	2
3.2 exit退出系统	3
3.3 queryTaskAssignment查询任务	4
3.4 addTaskAssignment新增任务	6
3.5 updateTask修改任务内容	7
3.6 deleteTask删除任务	8
3.7 taskPublish发布任务	8
3.8 cancelTask撤回任务	9
3.9 addTelecontrolContent遥控内容增加	10
3.10 queryTelecontrolContent遥控内容查询	11
3.11 queryDeviceRelation设备列表读取	11
3.12 queryField字段定义表读取	12
3.13 queryTeleData遥测数据表读取	14
3.14 queryDownData下行数据查询	14
3.15 uploadData上传数据	15
3.16 queryUpData上行数据查询	16
3.17 queryLog日志查询	17
3.18 deleteLog删除日志：	18
3.19 addUsers增加用户	19
3.20 queryUsers用户信息查询	20
3.21 editUsers编辑用户信息	21
3.22 deleteUsers删除用户	22
3.23 queryGroundStation地面站信息查询	23
3.24 addGroundStation新增地面站	25
3.25 deleteGroundStation删除地面站	27
3.26 updateGroundStation更改地面站信息	27
3.27 querySatellite卫星信息查询	29
3.28 addSatellite新增卫星	31
3.29 deleteSatellite删除卫星信息	33
3.30 updateSatellite更改卫星信息	34
3.31	queryAllSatellitesBycon查询星座下的所有卫星	36
3.32 queryConstellationList查询全部星座	37
3.33 queryConstellation查询星座信息	38
3.34 addConstellation新增星座	39
3.35 deleteConstellation删除星座	40
3.36 updateConstellation更改星座信息	40
3.37 teleDataDownload遥测数据导出	42
3.38 teleDateUpload遥测数据导入	42
3.39 teleDateDelete遥测数据删除	43
3.40 addMonitor添加监控器	44
3.41 queryMonitor查询监控器	44
3.42	deleteMonitor删除监控器	45
3.43	editMonitor编辑监控器	46
1文档说明
1.1编制说明
本文档主要描述卫星星座运管系统内部的数据交互场景，以及接口规范定义。
通过卫星星座运管系统的各项操作指令可以实现对不同星座下卫星状态的实时监控、任务分配、任务执行情况以及卫星数据上传、下载，支持卫星轨迹模拟显示以及星座、卫星、地面站信息更新。数据传输方式采用遥测、遥控、数据上行、数据下行方式进行。
1.2使用范围
卫星星座运管系统产品项目经理、相关业务人员，研发人员和测试人员。
1.3术语
遥测：以目标卫星为数据输出点，主要作用是对卫星各项运行参数进行处理分析，实现实时观测；
遥控：对多种用途目标卫星进行各项操作控制，可以下达操作命令实现对卫星行为的控制；
数据上行：可以实现对目标卫星的数据上传功能，如音频、图片、视频等；
数据下行：对目标卫星下传的图片、视频等数据进行收集处理，实现对观测数据的下载功能。
2.接口概述
2.1总则
本文档仅对API接口进行定义，具体的实现由各系统参考本规范文档和其它技术文档自行开发实现。
规范中使用的接口均都应该可以与中文数据库进行连接,本系统采用中文数据库。
2.2接口设计目的
	实现可以对多种用途卫星的遥测、遥控、数据上行、数据下行、轨迹实时模拟显示等的服气；
2.3接口设计原则
	1.正确原则，应保证提交和反馈的数据正确性；
	2.安全原则，应遵循安全要求；
	3.易用原则，应确保具有较高的易用性；
	4.扩展原则，应充分考虑可扩展性，在系统指标体系和业务发生变化时，以及在增加外部系统时能够方便的进行扩展；
	5.稳定原则，应确保系统运行的稳定性；
	6.高效原则，在数据查询时应该充分考虑系统运行效率，不能因数据量的增加而导致系统性能明显下降。
2.4报文约定
1.	字符集编码统一用UTF-8。
3．接口规范
3.1 login登录
权限：用户/管理员
接口地址：http://ip:port/login.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
username
String
无
Y
用户名
password
String
无
Y
密码
传入json示例
data={"username":"123","password":"1254655"}
输出参数
token
String
无
Y
令牌
响应消息
code
int
无
Y
状态码：1：成功，
0：失败
message
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“message”:”成功”,
“data”:{“token”:”ioahfoahfo”}
}
3.2 exit退出系统
权限：用户/管理员
接口地址：http://ip:port/exit.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
username
String
无
Y
用户名
token
String
无
Y
令牌
传入json示例
data={"userName":"123","token":"bdutnela9as"}
响应消息
code
int
无
Y
状态码：1：成功，
0：失败
message
String
无
Y
提示
JSON返回值示例

{
"code":1,
"message": "成功",“data”:{}}
3.3 queryTaskAssignment查询任务
权限：用户/管理员
接口地址：http://ip:port/queryTaskAssignment.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationid
String
无
N
星座编号
satelliteid
String
无
N
卫星编号

tasktype
int
无
N
任务类型：100:遥测 101:遥控
110:数据上行
111:数据下行
distrisign
Int
无
N
0:未发布1：请求发布2:已发布3：请求撤回4:已撤回5:已执行
plantarttime
datetime
无
N
任务开始时间

planstoptime
datetime
无
N
任务结束时间
传入json示例
data={“constellationid”:0001,”satelliteid”:0001,”tasktype”=1,”distrisign”=4,” taskstarttime”=”2019-03-03 14:00:00”,” taskstoptime”=”2019-03-03 14:02:00”}
输出参数
taskid
int
无
Y
任务编号
publishTime
String
无
Y
任务发布时间

satelliteid
String
无
Y
卫星编号

groundid
String
无
Y
地面站编号

tasktype
int
无
Y
任务类型：100:遥测 101:遥控
110:数据上行
111:数据下行

taskformutime
datetime
无
Y
任务制定时间

planstartime
datetime
无
Y
计划开始时间

planendtime
datetime
无
Y
计划结束时间

taskstarttime
datetime
无
Y
任务开始时间

taskendtime
datetime
无
Y
任务结束时间

distrisign
int
无
Y
0:未发布1：请求发布2:已发布3：请求撤回4:已撤回5:已执行

datadistrisign
boolean
无
Y
任务标志：
0：未分发，1：已分发

ack
int
无
Y
任务执行情况
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{ 
"code":1,
"message": "成功",
“data”: {“taskid”:1000,
“publishTime”:”2019-02-01 10:00:00”
“groundid”:111,
“satelliteid”:0001,
“tasktype”:1,
“taskreltime”:”2019-02-01 08:00:00”,
“planstarttime”:” 2019-03-02 10:00:00”,
“planendtime”:” 2019-02-01 10:01:00”,
“taskstartsime”:” 2019-02-01 10:00:00”,
“taskendtime”:” 2019-02-01 10:05:00”,
“distrisign”:4,
“datadistrisign”:1,
“ack”:”1000”}
}
接口说明：

3.4 addTaskAssignment新增任务
权限：用户/管理员
接口地址：http://ip:port/addTaskAssignment.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
groundid
String
无
Y
地面站编号
satelliteid
String
无
Y
卫星编号

tasktype
int
无
Y 
任务类型：100:遥测 101:遥控
110:数据上行
111:数据下行

planstarttime
datetime
无
Y
计划开始时间

planendtime
datetime
无
Y
计划结束时间
传入json示例
{"groundid":"123","satelliteId":"1254655",tasktype":"1",
"planstarttime":"2018-11-11 14:00:00","planendtime":"2018-11-11 14:10:00"}
输出参数
taskid
int
无
Y
任务编号
响应信息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{
"code":1,
"message":"成功",
taskid":1"}


3.5 updateTask修改任务内容
权限：用户/管理员
接口地址：http://ip:port/updateTask.do
请求方式：post
请求参数与响应消息相关信息如下（不同任务类型需要注意任务修改内容不一样）：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
taskid
int
无
Y
任务编号
传入json示例
data={“taskid”:451}
响应信息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
json返回值示例
{“code”:1,”message”:”成功”}
3.6 deleteTask删除任务
权限：用户/管理员
接口地址：http://ip:port/deleteTask.do
请求方式：delete
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
taskid
int
无
Y
任务编号
distrisign
Int
1
N
任务类型：100:遥测 101:遥控
110:数据上行111:数据下行
传入json示例
data={“taskid”:”151”}
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y

json返回值示例
{“code”:1,”message”:”成功”}
3.7 taskPublish发布任务
权限：用户/管理员
接口地址：http://ip:port/taskPublish.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
taskid
int
无
Y
任务编号
datadistrisign
boolean
0
Y
任务标志：
0：未分发，1：已分发
传入json示例
data={“taskid”:”515”}
输出数据
datadistrisign
boolean
无
Y
任务标志
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
json返回值示例
{
"code":1,
"message":"成功",
“datadistrisign”:”1”}

3.8 cancelTask撤回任务
权限：用户/管理员
接口地址：http://ip:port/cancelTask.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
taskid
int
无
Y
任务编号
传入json示例
data={"taskid":111}
响应信息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示

taskid
int
无
Y
任务编号
JSON返回值示例
{
"code":1,
"message":"成功",
"taskid":111}

3.9 addTelecontrolContent遥控内容增加
权限：用户/管理员
接口地址：http://ip/addTelecontrolContent.do
请求方式：post
请求参数与响应消息相关消息如下:

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
groundid
String
无
Y
地面站编号
satelliteid
String
无
Y
卫星编号

tasktype
int
无
Y
任务类型

planstarttime
datetime
无
Y
任务开始时间

planendtime
datement
无
Y
任务结束时间

taskcontent
blob
无
Y
任务内容
传入json示例
data={“groundid”:”afs151”,”satelliteid”:”4sdf”, ”tasktype”:”1”,
”planstarttime”:”2018-11-1114:00:00”,
”planendtime”:”2018-11-11 14:10:00”,
”taskcontent”:”5611554846545616515165646”
}
响应消息
code
int
无
Y
状态码：0：失败
1：成功
message
String
无
Y
提示
json返回值示例
{“code”:1,
“message”:”成功”}

3.10 queryTelecontrolContent遥控内容查询
权限：用户/管理员
接口地址：http://ip/queryTelecontrolContent.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationid
String
无
N
星座编号
satelliteid
String
无
N
卫星编号

beginTime
String
无
N
开始时间

endTime
String
无
N
结束时间
传入json示例
data={“constellationid”:”sdf”,” satelliteid”:”dsaf”,” 
beginTime”:”2018-11-1114:00:00”,”endTime”:”2018-11-1114:00:00”}
输出参数
taskID
int
无
Y
任务编号
constellationid
String
无
Y
星座编号

satelliteid
String
无
Y
卫星编号

groundid
String
无
Y
地面站编号

taskContent
String
无
Y
任务内容

taskTime
String
无
Y
任务执行时间
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“message”:”成功”,
[{“taskID”:222,“taskContent”：”iashduiha--aid-sjoaf09afa”},
{“taskID”:333,“taskContent”：”iashduiha--aid-sjoaf09afa”},
“taskID”:444,“taskContent”：”iashduiha--aid-sjoaf09afa”]
……}
3.11 queryDeviceRelation设备列表读取
权限：用户/管理员
接口地址：http://ip/queryDeviceRelation.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
satelliteId
String
无
Y
卫星编号
传入json示例
data={"satelliteId":"1254655"}
输出参数
deviceName
String
无
Y
设备名
parentName
String
无
Y
父设备名
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“message”:”成功”,
“deviceName”:”巴拉”,
“parentName”：”巴拉拉”
}

3.12 queryField字段定义表读取
权限：用户/管理员
接口地址：http://ip/queryField.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
satelliteId
String
无
Y
卫星编号
deviceName
String
无
N 
设备名null时,返回所有设备
传入json示例
data={"constellationId":"123","satelliteId":"1254655"}
输出参数
id
int
无
Y
主键
fieldName
String
无
Y
字段名

type
int
无
Y
数据类型

min
double
无
Y
最小值

max
double
无
Y
最大值

unit
String
无
Y
单位

sign
boolean
无
Y
显示标志

deviceName
String
无
Y 
设备名
响应消息
code
int
无
Y
状态码：0：失败1：成功

message
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“message”:”成功”,
“fieldName”:”拉力”,
“type”:”整型”,
“min”:”1”,
“max”:”444”,
“unit”:”N”,
“sign”:”1”,
“deviceName”:”燃料箱”
}
3.13 queryTeleData遥测数据表读取
权限：用户/管理员
接口地址：http://ip/queryTeleData.do
请求方式：post
请求参数与响应消息相关信息如下：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
satelliteId
String
无
Y
卫星编号
deviceName
String
无
Y
设备名

time1
datetime
无
Y
时间

time2
datatime
无
Y
时间
传入json示例
data={"satelliteId":"1254655","deviceName":"燃料箱"}
输出参数
......
......
无
......

......
......
无
......

响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“message”:”成功”,
“data”: [
]}

3.14 queryDownData下行数据查询
权限：用户/管理员
接口地址：http://ip:port/queryDownRecord.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
taskID
String
无
N
任务编号
constellationid
String
无
N
星座编号

satelliteid
String
无
N
卫星编号

starttime
datetime
无
N
开始时间

endtime
datetime
无
N
结束时间
传入json示例
data={“taskID”:”222”,“taskID”:”333”,“taskID”:”444”,“taskID”:”555”,
“taskID”:”666”}
输出参数
filename
String
无
Y
文件名
fileTime
String
无
Y
文件时间

fileSize
String
无
Y
文件大小

url
String
无
Y
文件存储位置的url
响应消息
code
int
无
Y
状态码：0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
“data”:[{“taskID”:”11”,“url”:” C:\Drivers\storage”},{……},……]
}
接口说明：此接口返回的是一个文件列表，下行数据存储地址为磁盘阵列，文件的存储路径为：\卫星星座运管系统\数据下行\星座编号\卫星编号\任务编号\文件；返回时要同时返回文件的生成时间和文件的大小。

3.15 uploadData上传数据
权限：用户/管理员
接口地址：http://ip:port/downloadData.do
请求方式：post
请求参数及返回值说明:

字段
类型
默认值
必须
备注
输入参数
date
json
无
Y
数据载体
data
file
file
无
Y
要上传的具体文件
taskID
int
无
Y
任务编号

constellationid
int
无
Y
星座编号

satelliteid
int
无
Y
卫星编号

taskstarttime
datetime
无
Y
任务开始时间

taskendtime
datetime
无
Y
任务结束时间
传入json示例
data={"file":"紫丁香.txt","constellationid":111, "satelliteid":222, "taskstarttime":"2019-04-18 14:00:00","taskendtime":" 2019-04-18 14:00:00"}
响应消息
code
int
无
Y
状态码：0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
}

3.16 queryUpData上行数据查询
权限：用户/管理员
接口地址：http://ip:port/queryDownData.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
taskID
数组
无
N
任务编号
constellationid
int
无
N
星座编号

satelliteid
int
无
N
卫星编号

starttime
datetime
无
N
开始时间

endtime
datetime
无
N
结束时间
传入json示例
date={“taskID”:”222”, “taskID”:”333”,“taskID”:”444”, “taskID”:”555”, “taskID”:”666”,……..}
输出参数
taskID
Int
无
Y
任务编号
fileName
String
无
Y
文件名

fileTime
String
无
Y
文件生成时间

fileSize
String
无
Y
文件大小

url
String
无
Y
文件存储位置的url
响应消息
code
int
无
Y
状态码：0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
“taskID”:”11”,
“url”:” C:\Drivers\storage”
}


3.17 queryLog日志查询
权限：用户/管理员
接口地址：http://ip:port/queryLog.do
请求方式：post
请求参数及返回值说明：


字段
类型
默认值
必须
备注
输入参数
date
json
无
Y
数据载体
data
starttime
datetime
无
Y
开始时间
stoptime
datatime
无
Y
停止时间
传入json示例
date={"starttime":"2018-01-01 14:00:00","stoptime":"2018-01-02 14:00:00"}
输出参数

数组
无
Y 
数组内容包括各任务的日志产生时间、产生日志模块以及具体事件。
time
datetime
无
Y
日志产生时间

module
String
无
Y
产生日志的模块

event
String
无
Y
具体事件
响应消息
code
int
无
Y
状态码：0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
“time”:”20191919 19:11”,
“module”：”登陆模块”,
“event”:”用户小陈登陆系统”,
}

3.18 deleteLog删除日志：
权限：用户/管理员
接口地址：http://ip:port/deleteLog.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
date
json
无
Y
数据载体
data
starttime
datetime
无
Y
开始时间
starttime
datatime
无
Y
结束时间
传入json示例
date={"time":"20191919 19:11"}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
}

3.19 addUsers增加用户
权限：管理员
接口地址：http://ip:port/addUsers.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
username
String
无
Y
用户名
password
String
无
Y
密码

permission
Int
2
Y
用户权限：
1：管理员，2：普通用户
传入json示例
data={“username”:”admin”,”password”:”123456”}
响应消息
code
int
无

状态码：
0：失败1：成功
message
String
无

成功
json返回值示例
{“code”:1,
”message”:”成功”
}

3.20 queryUsers用户信息查询
权限：用户/管理员
接口地址：http://ip:port/queryUsers.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
username
String
无
N
用户名
传入json示例
date={“username”:”admin”}
输出参数
username
String
无
Y
用户名
password
String
无
Y
密码（不可见加密）

createTime
datetime
无
Y
用户创建时间

permission
Int
无
Y
用户权限：
1：管理员，2：普通用户
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
“userName”：”小陈”,
“password”：”131654616”,
“createTime”:”20191919 19:11”,
“permission”:”1”,
}

3.21 editUsers编辑用户信息
权限：用户/管理员
接口地址：http://ip:port/editUsers.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
username
String
无
Y
用户名
password
String
无
Y
密码

createTime
datetime
无
N
用户创建时间

permission
int
无
Y
用户权限：
1-管理员，2-普通用户
传入json示例
{
“userName”：”小陈”,
“password”：”123465”,
 “permission”:”1”,
}
输出参数
username
String
无
Y
用户名
newpassword
String
无
Y
密码

newpermission
int
无
Y
用户权限：
1-管理员，2-普通用户
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
“userName”:”小陈”,
“newpassword”:”4454343”,
 “permission”:”1”,
}

3.22 deleteUsers删除用户
权限：管理员
接口地址：http://ip:port/deleteUsers.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
username
String
无
Y
用户名
传入json示例
data={"userName":"小陈"}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
}

3.23 queryGroundStation地面站信息查询
权限：用户/管理员
接口地址：http://ip:port/queryGroundStation.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
groundId
String
无
N
地面站编号
 groundName
String
无
N
地面站名称
传入json示例
data={“groundid”:110”}
输出参数
groundId
String
无
Y
地面站编号
groundName
String
无
Y
地面站名称

groundType
int
无
Y
地面站类型

groundTelemetryFre
String
无
Y
地面站遥测频率

groundTelemetryGain
String
无
Y
地面站遥测增益

groundTelecontrolFre
String
无
Y
地面站遥控频率

groundTelecontrolErp
String
无
Y
地面站遥控ERP值

dataDownFre
String
无
Y
数据下行频率

dataDownGain
String
无
Y
数据下行增益

dataUpFre
String
无
Y
数据上行频率

dataUpErp
String
无
Y
数据上行ERP值

lon
BigDecimal
无
Y
经度

lat
BigDecimal
无
Y
纬度

ip
String
无
Y
IP地址
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”,
“groundId”:”110”,
“groundName”:”地面站名字”,
“groundType”:01,
“groundTelemetryFre”:”111”,
“groundTelemetryGain”:”0.1”,
“groundTelecontrolFre”:”110.1”,
“groundTelecontrolErp”:”15”,
“dataDownFre”:”0.88”,
“dataDownGain”:”0.1”,
“dataUpFre”:”0.88”,
“dataUpErp”:”0.1”,
“lon”:”116.3979471”,
“lat”:”39.9081726”,
“ip”:”127.0.0.1”
}
3.24 addGroundStation新增地面站
权限：用户/管理员
接口地址：http://ip:/port/GroundStation.do
请求方式：post
请求参数及返回值说明：

字段
类型
 默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
groundId
String
无
Y
地面站编号
groundName
String
无
Y
地面站名称

groundType
int
无
Y
地面站类型

groundTelemetryFre
String
无
Y
地面站遥测频率

groundTelemetryGain
String
无
Y
地面站遥测增益

groundTelecontrolFre
String
无
Y
地面站遥控频率

groundTelecontrolErp
String
无
Y
地面站遥控ERP值

dataDownFre
String
无
Y
数据下行频率

dataDownGain
String
无
Y
数据下行增益

dataUpFre
String
无
Y
数据上行频率

dataUpErp
String
无
Y
数据上行ERP值

lon
BigDecimal
无
Y
经度

lat
BigDecimal
无
Y
纬度

ip
String
无
Y
IP地址
传入json示例
{
“code”:”1”,
“msg”:”成功”,
“groundId”:”110”,
“groundName”:”地面站名字”,
“groundType”:01,
“groundTelemetryFre”:”111”,
“groundTelemetryGain”:”0.1”,
“groundTelecontrolFre”:”110.1”,
“groundTelecontrolErp”:”15”,
“dataDownFre”:”0.88”,
“dataDownGain”:”0.1”,
“dataUpFre”:”0.88”,
“dataUpErp”:”0.1”,
“lon”:”116.3979471”,
“lat”:”39.9081726”,
“ip”:”127.0.0.1”,
}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”
}

3.25 deleteGroundStation删除地面站
权限：用户/管理员
接口地址：http://ip:port/deleteGroundStation.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
groundId
int
无
Y
地面站编号
传入json示例
data={"groundId":"123"}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”
}

3.26 updateGroundStation更改地面站信息
权限：用户/管理员
接口地址：http://ip:port/updateGroundStation.do
请求方式：put
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
groundId
String
无
Y
地面站编号
data
groundName
String
无
Y
地面站名称
groundType
int
无
Y
地面站类型

groundTelemetryFre
String
无
Y
地面站遥测频率

groundTelemetryGain
String
无
Y
地面站遥测增益

groundTelecontrolFre
String
无
Y
地面站遥控频率

groundTelecontrolErp
String
无
Y
地面站遥控ERP值

dataDownFre
String
无
Y
数据下行频率

dataDownGain
String
无
Y
数据下行增益

dataUpFre
String
无
Y
数据上行频率

dataUpErp
String
无
Y
数据上行ERP值

lon
BigDecimal
无
Y
经度

lat
BigDecimal
无
Y
纬度

ip
String
无
Y
IP地址
传入json示例
data={
“code”:1,
“msg”:”成功”,
“groundId”:”110”,
“groundName”:”地面站名字”,
“groundType”:01,
“groundTelemetryFre”:”111”,
“groundTelemetryGain”:”0.1”,
“groundTelecontrolFre”:”110.1”,
“groundTelecontrolErp”:”15”,
“dataDownFre”:”0.88”,
“dataDownGain”:”0.1”,
“dataUpFre”:”0.88”,
“dataUpErp”:”0.1”,
“lon”:”116.3979471”,
“lat”:”39.9081726”,
“ip”:”127.0.0.1”
}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:”1”,
“msg”:”成功”
}

3.27 querySatellite卫星信息查询
权限：用户/管理员
接口地址：http://ip:port/querySatellite.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
satelliteId
String
无
N
卫星编号
satelliteName
String
无
N
卫星名称
传入json示例
data={“satelliteId”:”112”}
输出参数
satelliteId
String
无
Y
卫星编号
nasaId
String
无
Y
NASA编号

satelliteName
String
无
Y
卫星名称

constellationId
int
无
Y
所属星座

satelliteType
String
无
Y
卫星类型

telemetryFre
String
无
Y
遥测频率

telemetryErp
String
无
Y
遥测ERP值

telecontrolFre
String
无
Y
遥控频率

telecontrolGain
String
无
Y
遥控接收增益

dataDownFre
String
无
Y
数据下行频率

dataDownErp
String
无
Y
数据下行ERP值

dataUpFre
String
无
Y
数据上行频率

dataUpGain
String
无
Y
数据上行接收增益

businessDownFre
String
无
Y
业务下行频率

businessDownErp
String
无
Y
业务下行ERP值

businessUpFre
String
无
Y
业务上行频率

businessUpGain
String
无
Y
业务上行接收增益

dipAngle
BigDecimal
无
Y
倾角

chek
BigDecimal
无
Y
升交点赤径

eccentricity
Float
无
Y
偏心率

semiMajorAxis
Float
无
Y
半长轴

perigeeAngle
BigDecimal
无
Y
近地点角距

perigeeTime
Float
无
Y
近地点时刻
响应消息
code
int
无
Y
状态码：
0：失败1：成功
msg
String
无
Y
提示
JSON返回值示例
{
“code”:1,
“msg”:”成功”
}


3.28 addSatellite新增卫星
权限：用户/管理员
接口地址：http://ip:port/addSatellite.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
satelliteId
String
无
Y
卫星编号
nasaId
String
无
Y
NASA编号

satelliteName
String
无
Y
卫星名称

constellationId
int
无
Y
所属星座

satelliteType
String
无
Y
卫星类型

telemetryFre
String
无
Y
遥测频率

telemetryErp
String
无
Y
遥测ERP值

telecontrolFre
String
无
Y
遥控频率

telecontrolGain
String
无
Y
遥控接收增益

dataDownFre
String
无
Y
数据下行频率

dataDownErp
String
无
Y
数据下行ERP值

dataUpFre
String
无
Y
数据上行频率

dataUpGain
String
无
Y
数据上行接收增益

businessDownFre
String
无
Y
业务下行频率

businessDownErp
String
无
Y
业务下行ERP值

businessUpFre
String
无
Y
业务上行频率

businessUpGain
String
无
Y
业务上行接收增益

dipAngle
BigDecimal
无
Y
倾角

chek
BigDecimal
无
Y
升交点赤径

eccentricity
Float
无
Y
偏心率

semiMajorAxis
Float
无
Y
半长轴

perigeeAngle
BigDecimal
无
Y
近地点角距

perigeeTime
Float
无
Y
近地点时刻
传入json示例
data={
“satelliteId”:”155fsf”,
“nasaId”:”dfgd55”,
“satelliteName”:”sdffa”,
“constellationId”:151,
“satelliteType”:”dfsdf”,
“telemetryFre”:”1”,
“telemetryErp”: ”1”,
“telecontrolFre”: ”1”,
“telecontrolGain”: ”1”,
“dataDownFre”: ”1”,
“dataDownErp”: ”1”,
“dataUpFre”: ”1”,
“dataUpGain”: ”1”,
“businessDownFre”: ”1”,
“businessDownErp”: ”1”,
“businessUpFre”: ”1”,
“businessUpGain”: ”1”,
“dipAngle”: ”1”,
“chek”: ”1”,
“eccentricity”: ”1”,
“semiMajorAxis”: ”1”,
“perigeeAngle”: ”1”,
“perigeeTime”: ”1”
}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{
"code":1,
"message": "成功"
}

3.29 deleteSatellite删除卫星信息
权限：用户/管理员
接口地址：http://ip:port/deleteSatellite.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
satelliteId
String
无
N
卫星编号
satelliteName
String
无
N
卫星名称
传入json示例
data={"satellite":"123"}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{
"code": 1,
"message": "成功"
}

3.30 updateSatellite更改卫星信息
权限：用户/管理员
接口地址：http://ip:port/updateSatellite.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
satelliteId
String
无
Y
卫星编号
data
nasaId
String
无
Y
NASA编号
satelliteName
String
无
Y
卫星名称

constellationId
int
无
Y
所属星座

satelliteType
String
无
Y
卫星类型

telemetryFre
String
无
Y
遥测频率

telemetryErp
String
无
Y
遥测ERP值

telecontrolFre
String
无
Y
遥控频率

telecontrolGain
String
无
Y
遥控接收增益

dataDownFre
String
无
Y
数据下行频率

dataDownErp
String
无
Y
数据下行ERP值

dataUpFre
String
无
Y
数据上行频率

dataUpGain
String
无
Y
数据上行接收增益

businessDownFre
String
无
Y
业务下行频率

businessDownErp
String
无
Y
业务下行ERP值

businessUpFre
String
无
Y
业务上行频率

businessUpGain
String
无
Y
业务上行接收增益

dipAngle
BigDecimal
无
Y
倾角

chek
BigDecimal
无
Y
升交点赤径

eccentricity
Float
无
Y
偏心率

semiMajorAxis
Float
无
Y
半长轴

perigeeAngle
BigDecimal
无
Y
近地点角距

perigeeTime
Float
无
Y
近地点时刻
传入json示例
data={
“satelliteId”:”1”,
“nasaId”:”1”,
“satelliteName”:”1”,
“constellationId”:1,
“satelliteType”:”1”,
“telemetryFre”:”1”,
“telemetryErp”:”1”,
“telecontrolFre”:”1”,
“telecontrolGain”:”1”,
“dataDownFre”:”1”,
“dataDownErp”:”1”,
“dataUpFre”:”1”,
“dataUpGain”:”1”,
“businessDownFre”:”1”,
“businessDownErp”:”1”,
“businessUpFre”:”1”,
“businessUpGain”:”1”,
“dipAngle”:”1”,
“chek”:”1”,
“eccentricity”:”1”,
“semiMajorAxis”:”1”,
“perigeeAngle”:”1”,
“perigeeTime”:”1”
}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例

{
"code":1,
"message":"成功"
}
3.31	queryAllSatellitesBycon查询星座下的所有卫星
权限：用户/管理员
接口地址：http://ip:port/queryAllSatellitesBycon.do
请求方式：post
请求参数及返回值说明:

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationId
String
无
Y
星座编号
传入json示例
data={"constellationId":"123"}
输出参数
satelliteId
String
无
Y
卫星编号
satelliteName
String
无
Y
卫星名称
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{ 
"code": 1,
"message": "成功",
{“satelliteId”:”111”,
“satelliteName”:”111”},{……}
}
3.32 queryConstellationList查询全部星座
3	权限：用户/管理员
4	接口地址：http://ip:port/queryConstellationList.do
5	请求方式：post
6	请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
传入json示例
data={}
输出参数
constellationId
String
无
Y
星座编号
constellationName
String
无
Y
星座名称

constellationType
int
无
Y
星座类型

constellationOwners
String
无
Y
星座所属者
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{"code":1,
"message":"成功",
“data”:[{
“constellationId”:”14”,
“constellationName”:”41”,
“constellationType”:01,
“constellationOwners”:”242”
},{……},……]
}

3.33 queryConstellation查询星座信息
权限：用户/管理员
接口地址：http://ip:port/queryConstellation.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationId
int
无
Y
星座编号
传入json示例
data={"constellationId":"123"}
输出参数
constellationId
String
无
Y
星座编号
constellationName
String
无
Y
星座名称

constellationType
int
无
Y
星座类型

constellationOwners
String
无
Y
星座所属者
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{"code":1,
"message":"成功",
“data”:[{
 “constellationId”:”14”,
“constellationName”:”41”,
“constellationType”:01,
“constellationOwners”:”242”}]
}

3.34 addConstellation新增星座
权限：用户/管理员
接口地址：http://ip:port/addConstellation.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationId
String
无
Y
星座编号
constellationName
String
无
Y
星座名称

constellationType
int
无
Y
星座类型

constellationOwners
String
无
Y
星座所属者
传入json示例
data={
“constellationId”:”14”,
“constellationName”:”41”,
“constellationType”:01,
“constellationOwners”:”242”
}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{"code":1,"message":"成功"
“data”:{}
}

3.35 deleteConstellation删除星座
权限：用户/管理员
接口地址：http://ip:port/deleteConstellation.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationId
String
无
N
星座编号
constellationName
String
无
N
星座名称
传入json示例
data={"constellationId":"123"}
响应消息
code
int
无
Y
状态码：
0：失败1：成功
message
String
无
Y
提示
JSON返回值示例
{"code":1,
"message":"成功"
“data”:{}
}

3.36 updateConstellation更改星座信息
权限：用户/管理员
接口地址：http://ip:port/updateConstellation.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
constellationId
String
无
Y
星座编号
constellationName
String
无
Y
星座名称

constellationType
int
无
Y
星座类型

constellationOwners
String
无
Y
星座所属者
传入json示例
data={
“constellationId”:”14”,
“constellationName”:”41”,
“constellationType”:01,
“constellationOwners”:”242”
}
输出参数
constellationId
String
无
Y
星座编号
constellationName
String
无
Y
星座名称

constellationType
int
无
Y
星座类型

constellationOwners
String
无
Y
星座所属者
响应消息
code
int
无
Y
状态码：

message
String
无
Y
提示
JSON返回值示例
{"code":1,
"message":"成功",
“data”:
{“constellationId”:”14”,
“constellationName”:”41”,
“constellationType”:01,
“constellationOwners”:”242”}
}

3.37 teleDataDownload遥测数据导出
权限：用户/管理员
接口地址：http://ip:port/teleDataDownload.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
starttime
datetime
无
Y
开始时间
stoptime
datetime
无
Y
结束时间
传入json示例
data = {“starttime”:”2019-04-10 12:00:00”,
”stoptime”:”2019-04-12 12:00:00”}
输出参数
file
String
无
Y
文件
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
json返回值示例
{
“code”:1,”message”:”成功”,
“data”:{“file”:”(星座+卫星+设备名+时间段).sql”}
}

3.38 teleDateUpload遥测数据导入
权限：用户/管理员
接口地址：http://ip:port/teleDateUpload.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
file
String
无
Y
文件
传入json示例
data={“file”:”(星座+卫星+设备名).sql”}
响应消息
code
int
无
Y
状态码：0：失败1：成
message
String
无
Y
提示
json返回值示例
{“code”:1,” message”:”成功”
“data”:{}
}

3.39 teleDateDelete遥测数据删除
权限：用户/管理员
接口地址：http://ip:port/teleDateDelete.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
starttime
datetime
无
Y
开始时间
stoptime
datetime
无
Y
结束时间
传入json示例
data = {“starttime”:”2019-04-10 12:00:00”,
”stoptime”:”2019-04-12 12:00:00”}
响应消息
code
int
无
Y
状态码：0：失败1：成功
message
String
无
Y
提示
json返回值示例
{“code”:1,”message”:”成功”,
“data”:{“file”:” (星座+卫星+设备名+时间段).sql”}
}

3.40 addMonitor添加监控器
权限：管理员
接口地址：http://ip:port/addMonitor.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
monitorStation
String
无
Y
监控器位置
monitorid
String
无
Y
监控器编号

monitorUri
String
无
Y
监控器连接地址
json传入示例
data={“monitorStation”:”位置”,”monitorId”:”bianhao”,”monitorUri”:
” rtsp://admin:12345@192.0.0.64:554/h264/ch1/main/av_stream”}
输出参数
data
json
无
Y
数据载体
data
无
无
无
无
无
响应消息
code
int
无
Y
状态码：1：成功0：失败
message
String
无
Y
提示
json返回值示例
{“code”:1,“message”:”成功”, ”data”:{}}

3.41 queryMonitor查询监控器
权限：用户/管理员
接口地址：http://ip:port/queryMonitor.do
请求方式：post
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
monitorStation
String
无
N
监控器位置，未输入=全部
monitorid
String
无
N
监控器编号，未输入=全部
json传入示例
data={“monitorStation”:”位置”}
输出参数
data
json
无
Y
数据载体
data
monitorStation
String
无
Y
监控器位置
monitorid
String
无
Y
监控器编号

monitorUri
String
无
Y
监控器连接地址
响应消息
code
int
无
Y
状态码：1：成功0：失败
message
String
无
Y
提示
json返回值示例
{“code”:1,“message”:”成功”,
”data”:[{ “monitorStation”:”位置”,”monitorId”:”bianhao”,”monitorUri”:
”rtsp://admin:12345@192.0.0.64:554/h264/ch1/main/av_stream”},{……},……]
}
接口说明：输入监控位置，返回所有符合条件的监控数据；输入监控编号，只返回当前监控信息。

3.42	deleteMonitor删除监控器
权限：管理员
接口地址：http://ip:port/deleteMonitor.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
monitorid
String
无
Y
监控器编号
json传入示例
data={“monitorStation”:” bianhao”}
输出参数
data
json
无
Y
数据载体
data
无
无
无
无
无
响应消息
code
int
无
Y
状态码：1：成功0：失败
message
String
无
Y
提示
json返回值示例
“code”:1,“message”:”成功”, ”data”:{}

3.43	editMonitor编辑监控器
权限：管理员
接口地址：http://ip:port/editMonitor.do
请求方式：delete
请求参数及返回值说明：

字段
类型
默认值
必须
备注
输入参数
data
json
无
Y
数据载体
data
monitorStation
String
无
Y
监控器位置
monitorid
String
无
Y
监控器编号

monitorUri
String
无
Y
监控器连接地址
json传入示例
data={“monitorStation”:”位置”,”monitorId”:”bianhao”,”monitorUri”:
” rtsp://admin:12345@192.0.0.64:554/h264/ch1/main/av_stream”}
输出参数
data
json
无
Y
数据载体
data
无
无
无
无
无
响应消息
code
int
无
Y
状态码：1：成功0：失败
message
String
无
Y
提示
json返回值示例
{“code”:1,“message”:”成功”, ”data”:{}}




