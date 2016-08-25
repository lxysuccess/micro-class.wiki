Welcome to the micro-class wiki!
# 接口文档
请求参数为JSON形式，http报文头中加上 Content-Type:application/json，无参数为GET，有参数为POST
#####Tips：返回参数中默认包含
-->status（此次请求（操作）是否成功：是：1,否：0,token相关：2）
-->msg（提示信息）

## 一、首页
#### 1、获取轮播图片请求 /api/v1/course/slide/list   （已完成）
|key|说明|
|---|---|
|deviceId|发送请求的设备id（非必须）|
|X-YZMC-LogonToken|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|courseId|课程ID|
|-->|slidePicPath|轮播图片地址|
|-->|isSubcribe|用户是否订阅，是1，否0|

#### 2、首页推荐视频 /api/v1/course/{courseType}Recommend    courseType=freeLasted()、chargeLasted()
|key|说明|
|---|---|
|page|页面|
|size|一页的数量|
#### 响应
|key|说明||
|---|---|---|
|data|json的数组（只返回4个课程数据）||
|-->|recommendTitle|该栏目标题（如：免费最新，收费最新）|
|-->|list|数据列表|
||-->|title(课程标题)|
||-->|courseId(课程ID)|
||-->|coursePicPath(课程介绍图片地址)|

#### 3-1、免费排行榜列表 /api/v1/course/freeRankingList
|key|说明|
|---|---|
|deviceId|发送请求的设备id（非必须）|
|X-YZMC-LogonToken|令牌(非必须)|
|page|页码|
|size|一页的数量|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|order(排名)|
|-->|title(课程标题)|
|-->|courseId(课程ID)|
|-->|coursePicPath(课程介绍图片地址)|
|-->|teacherName(教师名字)|
|-->|clickCount(点击次数)|

#### 3-2、收费排行榜列表 /api/v1/course/chargeRankingList
|key|说明|
|---|---|
|deviceId|发送请求的设备id（非必须）|
|X-YZMC-LogonToken|令牌(非必须)|
|page|页码|
|size|一页的数量|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|order(排名)|
|-->|title(课程标题)|
|-->|courseId(课程ID)|
|-->|coursePicPath(课程介绍图片地址)|
|-->|teacherName(教师名字)|
|-->|clickCount(点击次数)|
|-->|price(售价，免费时为0)|


#### 4、搜索 /api/v1/course/search （已完成）
|key|说明|
|---|---|
|keyWord|发送搜索关键词|
|page|请求列表的页码|
|size|一页的内容数量|
|X-YZMC-LogonToken|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|title(课程标题)|
|-->|courseId(课程ID)|
|-->|coursePicPath(课程介绍图片地址)|
|-->|teacherName(教师名字)|
|-->|clickCount(点击次数)|
|-->|price(售价，免费时为0)|

#### 5、请求课程详情信息 /api/v1/course/detail   （已完成）
|key|说明|
|---|---|
|courseId|课程ID|
|X-YZMC-LogonToken|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isSubscribe（是否订阅了该课程：是：1，否：0）|
|-->|title(课程标题)|
|-->|courseId(课程ID)||
|-->|coursePicPath(课程介绍图片地址)|
|-->|teacherName(教师名字)|
|-->|teacherPicPath(教师照片)|
|-->|clickCount(点击次数)|
|-->|price(售价，免费时为0)|
|-->|teacherTitle(教师职称)|
|-->|teacherIntroduction(教师简介)|
|-->|courseIntroduction(课程简介)|


#### 6、请求课程目录 /api/v1/course/catalog
|key|说明||
|---|---|---|
|-->|courseId|课程id|
|-->|X-YZMC-LogonToken|令牌|

#### 响应
|key|说明||||
|---|---|---|---|---|
|data|json的数组||
|-->|status|请求情况： 成功：1 失败：0|
|-->|msg|提示|
|-->|listData||
||-->|chapterTitle|章节名|
||-->|resourceList|资源信息|
|||-->|title|资源名|
|||-->|order|排序|
|||-->|isView|是否学习|
|||-->|type|资源类型|
|||-->|itemResourceId|资源id|


#### 7、请求练习 /api/v1/exercise (已完成)
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|X-YZMC-LogonToken|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isAllowed|是否有权限使用该资源：是：1,否：0|
|-->|msg|提示|
|-->|title|题目内容|
|-->|choiceA|A选项|
|-->|choiceB|B选项|
|-->|choiceC|C选项|
|-->|choiceD|D选项|
|-->|answer|答案选项：A、B、C、D|
|-->|analysis|分析内容|


#### 8、记录练习情况 /api/v1/exercise/record
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|X-YZMC-LogonToken|令牌|
|userChoice|用户选择的答案|
|isTrue|用户是否答对|

#### 响应
|key|说明||
|---|---|---|

#### 9-1、请求视频播放 /api/v1/video  （已完成）
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|X-YZMC-LogonToken|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isAllowed|是否有权限使用该资源：是：1,否：0|
|-->|msg|提示|
|-->|videoId|polyv视频Id|
|-->|exerciseTime|习题出现时间|
|-->|itemResourceId|习题资源ID|
|-->|score|该视频获得的用户平均分|

#### 9-2、请求视频字幕 /api/v1/video/subtitle/list  （已完成）
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|X-YZMC-LogonToken|令牌(非必须)|
|keyWord|搜索关键词|
|page|开始页|
|size|每页长度|

#### 响应
|key|说明|||
|---|---|---|---|
|data|json的数组|
|-->|listData|list数据|
||-->|time|视频时间|
||-->|subtitle|对应语句|

#### 9-3、请求视频随机练习 /api/v1/video/randomExercise  （已完成）
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID（video）|
|X-YZMC-LogonToken|令牌(非必须)|


#### 响应
|key|说明|||
|---|---|---|---|
|data|json的数组|
|-->|count|该视频随机出现的习题数量|
|-->|listData|list数据|
||-->|itemResourceId|练习资源id|
||-->|startTime|练习开始时间|


#### 10、请求小贴士 /api/v1/course/tips  （已完成）
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|X-YZMC-LogonToken|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isAllowed|是否有权限使用该资源：是：1,否：0|
|-->|msg|提示|
|-->|content|贴士内容|

#### 11、订阅课程（待商讨） /api/v1/course/subscribe
|key|说明||
|---|---|---|
|courseId|课程ID|
|X-YZMC-LogonToken|令牌|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|msg|提示|
|-->|status|1,0|

#### 12、评论列表 /api/v1/comment/list   （已完成）
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|X-YZMC-LogonToken|令牌（可选）|
|page|页码|
|size|一页评论的数量|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|score|评分|
|-->|listData|评论列表|
||-->|userId|用户ID|
||-->|nickname|评论用户名|
||-->|commentId|评论ID|
||-->|content|评论内容|
||-->|publishTime|发表时间|

#### 13、发表评论 /api/v1/comment/publish  （已完成）
|key|说明||
|---|---|---|
|itemResourceId|评论资源对象ID|
|content|评论内容|
|X-YZMC-LogonToken|令牌|
|score|评分|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|status|发表是否成功：是：1,否：0|
|-->|msg|提示|

#### 14、评分 /api/v1/comment/score/marking  （已完成）
|key|说明||
|---|---|---|
|itemResourceId|评分资源对象ID|
|X-YZMC-LogonToken|令牌|
|score|分数|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|status|发表是否成功：是：1,否：0|
|-->|msg|提示|

#### 15、获取用户个人评分 /api/v1/comment/score/personal   （已完成）
|key|说明||
|---|---|---|
|itemResourceId|评分资源对象ID|
|X-YZMC-LogonToken|令牌|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|status|是否成功：是：1,否：0,token问题：2（msg可能为:您尚未登录；您尚未购买该课程；）|
|-->|msg|提示|
|-->|score|分数(如果未评价就返回“0”)|

#### 16、请求解析二维码资源 /api/v1/barcode/
|key|说明||
|---|---|---|
|barcode|二维码字符串|
|X-YZMC-LogonToken|令牌|
|identify|发送请求方标识（判断是否为信任应用）字符串暂时为：acc-study|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|status|是否成功：是：1,否：0,token问题：2（msg可能为:您尚未登录；您尚未购买该课程；）|
|-->|msg|提示|
|-->|courseId|扫描资源所在的课程ID|
|-->|type|所扫描资源类型，EXERCISE，TEXT，VIDEO|
|-->|itemResourceId|所扫描资源ID|
|-->|isSubcribe|用户是否订阅，是1，否0|