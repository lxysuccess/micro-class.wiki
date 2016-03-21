Welcome to the micro-class wiki!
# 接口文档
请求参数为JSON形式，http报文头中加上 Content-Type:application/json，无参数为GET，有参数为POST

## 一、首页
#### 1、获取轮播图片请求 /api/v1/course/slide/list
|key|说明|
|---|---|
|deviceId|发送请求的设备id（非必须）|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|courseId|课程ID|
|-->|slidePicPath|轮播图片地址|

#### 2、首页推荐视频 /api/v1/course/{courseType}Recommend    courseType=free、hot
|key|说明|
|---|---|
|无||
#### 响应
|key|说明||
|---|---|---|
|data|json的数组（只返回4个课程数据）||
|-->|recommendTitle|该栏目标题（如：免费好课，人气好课）|
|-->|list|数据列表|
||-->|title(课程标题)|
||-->|courseId(课程ID)|
||-->|coursePicPath(课程介绍图片地址)|

#### 3、排行榜列表 /api/v1/course/rankingList
|key|说明|
|---|---|
|deviceId|发送请求的设备id（非必须）|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|type（列表类型，free：免费；hot：人气）|
|-->|order(排名)|
|-->|title(课程标题)|
|-->|courseId(课程ID)|
|-->|coursePicPath(课程介绍图片地址)|
|-->|teacherName(教师名字)|
|-->|clickCount(点击次数)|
|-->|price(售价，免费时为0)|

#### 4、搜索 /api/v1/course/search
|key|说明|
|---|---|
|keyWord|发送搜索关键词|
|page|请求列表的页码|
|size|一页的内容数量|
|token|令牌(非必须)|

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

#### 5、请求课程详情信息 /api/v1/course/detail
|key|说明|
|---|---|
|courseId|课程ID|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|title(课程标题)|
|-->|courseId(课程ID)||
|-->|coursePicPath(课程介绍图片地址)|
|-->|teacherName(教师名字)|
|-->|teacherPicPath(教师照片)|
|-->|clickCount(点击次数)|
|-->|price(售价，免费时为0)|
|-->|teacherIntroduction(教师简介)|
|-->|courseIntroduction(课程简介)|


#### 6、请求课程目录 /api/v1/course/catalog
|key|说明||
|---|---|---|
|courseId|课程ID|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|chapterTitle|章节标题|
|-->|resourceList|对应章节的资源列表|
||-->|order(资源顺序)|
||-->|type(资源类型：视频：1，小贴士：2，练习：3)|
||-->|teacherName(教师名字)|
||-->|itemResourceId(元素资源ID)|
||-->|specialSign(特殊标示：新添加：1，重点掌握：2，难点：3)|

#### 7、请求练习 /api/v1/exercise
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isAllowed|是否有权限使用该资源：是：true,否：false|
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
|token|令牌(非必须)|
|userChoice|用户选择的答案|
|isTrue|用户是否答对|

#### 响应
|key|说明||
|---|---|---|

#### 9、请求视频播放 /api/v1/video
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isAllowed|是否有权限使用该资源：是：true,否：false|
|-->|msg|提示|
|-->|videoUrl|视频URL|
|-->|exerciseTime|习题出现时间|
|-->|itemResourceId|习题资源ID|

#### 10、请求小贴士 /api/v1/course/tips
|key|说明||
|---|---|---|
|itemResourceId|元素资源ID|
|token|令牌(非必须)|

#### 响应
|key|说明||
|---|---|---|
|data|json的数组||
|-->|isAllowed|是否有权限使用该资源：是：true,否：false|
|-->|msg|提示|


## 二、全部课程
#### 1、请求分类信息 /api/v1/course/classify/list
|key|说明||
|---|---|---|
|无|||
#### 响应
|key|说明||
|---|---|---|
|data|json数组||
|-->|allCourseCount|所有课程统计|
|-->|list|分类信息列表|
||-->|title(分类标题)|
||-->|introduction(分类介绍)|
||-->|classifyPicPath(分类介绍图片地址)|

#### 2、请求某分类课程 /api/v1/course/listByClassify
|key|说明||
|---|---|---|
|classifyId|类型ID||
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

#### 2、请求某分类课程 /api/v1/course/listByClassify
|key|说明||
|---|---|---|
|classifyId|类型ID||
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
