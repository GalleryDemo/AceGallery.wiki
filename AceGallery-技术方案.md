
## 版本更新记录

| 版本号 | 修改章节 | 修改内容简述 | 更改日期 |
| :----: | :----: | :----: | :----: |
| v1.0 | | 创建初稿 | 2019.11.12 |

## 1 概述
* 组名： A队
* 成员：
    * 组长：杨津茏
    * 副组长：王志明，程祥
* 项目名称：AceGallery
* 仓库地址：https://github.com/GalleryDemo/AceGallery
   
## 2 项目背景

### 2.1 项目背景介绍

### 2.2 总体业务需求

#### 2.2.1 列表界面：
* 读取手机存储的图片，视频（读取路径可配置，default path：sdcard/DCIM）
* 以时间轴形式列表展示缩略图，缩略图中添加底部菜单栏
* 可通过点击媒体文件缩略图跳转到对应媒体文件的大图预览界面

#### 2.2.2 展示界面：
* 支持视频播放
* 支持左右滑动切换
* 支持双击、双指拖拽缩放

### 2.3 总体技术需求

#### 2.3.1 列表界面：
* 数据规模：能够处理1w数量级的图片
* 冷启动速度：< 1s
* 滑动帧率：应稳定在60FPS
* 内存占用：< 512M

#### 2.3.2 展示界面：
* 实现区域解码，能够处理300M大小的图片
* 支持视频格式：
  * 编码标准：H.264，H.265
  * 显示格式：1080p

## 3 项目总体设计

## 4 项目架构
### 4.1 层级架构图
![框架图](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=FrameDiagram.drawio#R5Zpdb9owFIZ%2FDZeVcBwCXBb6qVGpK1Mn7WZykwPx6sTMOAX66%2BeAAyQ2ExNJSNerJCf%2BiJ%2Fz%2Bpxj2hYeRstbQWbhAw%2BAtZx2sGzhq5bjILfdU5fUstpYvH5%2FY5gKGuhGO8OYvoM2trU1oQHMcw0l50zSWd7o8zgGX%2BZsRAi%2ByDebcJafdUamYBjGPmGm9TsNZLix9pzuzn4HdBpmMyNPry8iWWO9knlIAr7YM%2BHrFh4KzuXmLloOgaXwMi6bfjcH3m4%2FTEAsj%2BkwnP98SsL%2Bbe%2FL3ZsffgUnTH5cuPrj3ghL9Ir118pVhkDwJA4gHaXdwoNFSCWMZ8RP3y6U05UtlBFTT0jdThmZz3XTCWVsyBkX6jnmseow0LOBkLA8uA60paNkBTwCKVaqie7Q0Z%2BsBYX6%2Bnmxc0%2B3rW3hnms6mZFoSUy3Q%2B%2BoqRsN7h8gYgtDj6lpBwF9y7H0fiepuwdq9fKCMDqNW%2FhStfiVzCWdrHYN1N1UX9nmerMeK2%2BtY%2FiSGp6iKb2SKwYTWY6GunkNdZCpIc%2BzaAh5VWmoY2joAQJK7uMJHwCJTwNYArFegZhnIeZaiLlVAfNKDlzlqwpbItM2G%2BRUVVlk6jcPEm7nKTmWvefY4nd1ew%2BVnQQnPJZj3ReVkfLQEcysyqqOGTKYPatKjV8GZCZBNE5m1s1olVllmxE5BrLHkMvGICuqrAHxC5lpcSSSIfFDOA1X9WVqIWF6jgUmqjNhIjNj3kfq%2BLLetiNOAosE00IyD24uBX%2BFAi4Lwaxm8xUuNTAepDCpOldd6hcRDYJ0Gqun8r7cd1YZocEt1DIW1yCbzp3KXNM1XPMtFECCR3XUvV6Cn0h%2BYnyoXfBu58iAiyuj2jODx1rmDyRWum880GIKs4YQG9HqQohZT45BULXX38kLa3xILia488dkx8xvZy8Duo2rNR0zcz2Bv%2FIZiGcKi6bLrhAYt4DPto0dM93cChqMyIon8oMExwJUfPbYmKWx%2FRxOIxjRGC7ZSxJZlfpf1lcoq9ozwWNLfYXrrK%2BweVjd%2BubA4etTeMa1xPaaPeManlmfifXJ5LNsmY53xJaxVSbVOcasTNYHxc%2FjE3yET7q1usQsg1JvPH6EdI2Lv2BaiiDUqzVfm0XQYYE3jOb2F4u%2F0OxbYPYrg2k7GMLrgDRemB6uDaV63P21f%2F1u738m8PUf)

### 4.2 流程图

## 5 评审记录

