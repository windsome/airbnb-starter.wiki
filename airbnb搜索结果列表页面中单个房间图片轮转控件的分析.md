![1](https://gitlab.com/letfly/cau-farm/uploads/6d3f8ba410b2f28e7c371601549fccbd/1.png)

# 图片轮转首先使用bootstrap的row-col机制进行排列。
```
<div class="listings-container">
      <div class="row">
          <div class="col-sm-12 row-space-2 col-md-6"/>
          <div class="col-sm-12 row-space-2 col-md-6"/>
          <div class="col-sm-12 row-space-2 col-md-6"/>
          <div class="col-sm-12 row-space-2 col-md-6"/>
          <div class="col-sm-12 row-space-2 col-md-6"/>
          <div class="col-sm-12 row-space-2 col-md-6"/>
          <div class="col-sm-12 row-space-2 col-md-6"/>
     </div>
</div>
```
这个部分的定位由row和col-sm-12 row-space-2 col-md-6决定，包含区域大小则由内部组件撑起来。

# 每一个column内都是一个react控件，此控件内部包含了两个部分为：响应式的图片轮转，文字介绍。
```
<div data-lat="39.85353640239184" data-lng="116.43383791225232" data-name="利欧的房间2" data-url="/rooms/7429617?checkin=01%2F28%2F2016&amp;checkout=02%2F25%2F2016&amp;s=c2H5JN0R" data-user="16128825" data-id="7429617" data-instant-book="false" data-price="<sup>￥</sup>2823<sup></sup>" data-has-superhost-badge="false" data-has-new-listing-badge="false" data-star-rating="4.5" data-review-count="6" class="listing" itemscope="" itemtype="http://schema.org/Enumeration" >
    <div class="panel-image listing-img"/>
    <div class="panel-body panel-card-section"/>
</div>
```
外面这个div的class为listing，只是用来被子控件引用，并未包含样式，大小由内部两个组件控制。

# 图片轮播组件由两个css样式```panel-image listing-img```控制，这是重点，这里真正控制了组件大小
```
.listing-img {
    overflow: hidden;
    padding-bottom: 67%;
}
.panel-image {
    position: relative;
}
```
通过 ```padding-bottom: 67%;``` ，这里的67%是相对父控件（即listing）宽度的比例，所以这里图片的显示比例为4:3。  
通过 ```position: relative;``` ，使得下面的文字显示组件能在其后显示。注意：一定得是relative，否则显示不正常，下面的组件可能覆盖他。  
panel-image组件内部由多个子组件：
```
<div class="listing-description wl-data-7429617"/>
<a href="/rooms/7429617?checkin=01%2F28%2F2016&amp;checkout=02%2F25%2F2016&amp;s=c2H5JN0R" target="listing_7429617" class="media-photo media-cover"/>
<div class="target-prev target-control block-link"/>
<a href="/rooms/7429617?checkin=01%2F28%2F2016&amp;checkout=02%2F25%2F2016&amp;s=c2H5JN0R" target="listing_7429617" class="link-reset panel-overlay-bottom-left panel-overlay-label panel-overlay-listing-label"/>
<div class="target-next target-control block-link"/>
<div class="panel-overlay-top-right wl-social-connection-panel"/>
```
所有子组件都是```position: absolute;```，其中第二个组件a链接```media-photo media-cover```是我们的重点，这个组件完成了响应式图片的显示。

# a链接中由个div，里面又有一个image，完成了图片响应式显示
```
                  <div class="listing-img-container media-cover text-center">
                      <img itemprop="image" data-current="0" src="https://z0.muscache.com/ac/pictures/9" class="img-responsive-height" alt="利欧的房间2">
                  </div>
```
其中的css样式为：
```
.listing-img-container {
    z-index: 1;
}
.media-cover {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    right: 0;
}
.text-center {
    text-align: center;
}
```
其中 ```listing-img-container``` ，可以先不考虑，主要是用来处理与其他同级层之间的显示关系，比如左右切换图片，图片改变的时候不要盖住爱心及个人头像。** ```text-center``` 用来将内部img居中，当图片是长条型（高度比宽度大，确切的说是width:height<4:3）时会看到旁边有灰边。 ```media-cover``` 的position是absolute，并且top,bottom,left,right均为0，也是用来居中。这部分的两个样式非常重要**。

# img的样式也非常重要
```
.img-responsive-height {
    width: auto;
    height: 100%;
}
img {
    vertical-align: middle;
}
img {
    border: 0;
}
```
**其中 ```img-responsive-height``` 将img的高设满，宽度自动，这样的话，如果一个图片很扁（高度很小，宽度很大）则图片会被拉伸模糊，并且会截掉一大部分。**  
我一般设置成如下
```
.img-responsive-height {
    max-width: 100%;
    max-height: 100%;
}
```
**这样设置后，图片能显示全，但很扁的图片就显示在上面，下面为空白。**

# 总结起来，响应式图片的写法如下
```
<style type="text/css">
.responsive-imgh {
	heigth:100%;
	width:auto;
}
.responsive-imgw {
	width:100%;
	heigth:auto;
}
.responsive-imgwh {
	max-width:100%;
	max-height:100%;
}
.responsive-inner {
	position:absolute;
	height:100%;
	width:100%;
	text-align:center;
}
.responsive-outer {
	position:relative;
	padding-bottom:67%;
	width:100%;
}
</style>

<div id="house1" style="float:left;width:30%;">
  <div id="outer" class="responsive-outer" style="background-color:#790;">
    <div id="inner" class="responsive-inner" style="background-color:#700;">       
      <img id="image" src="http://pic3.zhongsou.com/image/380f1c36f4a226fadf0.jpg" class="responsive-imgwh" alt="Responsive image" />
    </div>
  </div>
  <div id="description">
    <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
    <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  </div>
</div>
```
其中 ``` .responsive-imgwh,.responsive-imgw,.responsive-imgwh,.responsive-inner ``` 内容可以固定不变，id为image和inner的控件用来确定了内部img的显示方式，外面的outer确定了控件的大小。
outer确定大小的方式有很多种，大部分是根据外面控件来确定宽高，用padding-bottom:67%;可以将此控件固定为4:3的比例显示图片。


#Html例子：
```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<!-- saved from url=(0045)http://blog.bingo929.com/vertical-center.html -->
<html xmlns="http://www.w3.org/1999/xhtml"><head><meta http-equiv="Content-Type" content="text/html; charset=GBK">

<title>CSS响应式图片测试</title>
<style type="text/css">
* {
  box-sizing:border-box;
}
.img1 {
  background: #eee url(http://lorempixum.com/100/100/nature/4) no-repeat;
}
.img2 {
  height: 300px;
  width: 300px;
  margin: 150px auto;
  background: #eee url(http://www.newynewz.com/uploads/150610/3-15061019404H56.jpg) no-repeat;
}
.img3 {
  height: 300px;
  width: 300px;
  margin: 150px auto;
  background: #eee url(http://pic3.zhongsou.com/image/380f1c36f4a226fadf0.jpg) no-repeat;
}
.img4 {
  height: 300px;
  width: 300px;
  margin: 150px auto;
  background: #eee url(http://img1.pop-fashion.com/fashion/graphic/20120411/middle/B-149416.jpg) no-repeat;
}
.title {
  background-color:rgba(0,0,0,0.1);
  margin:0 auto;
  padding:0 auto;
}
.center1 {
  top: 50%;
  left: 50%;
  background-color: #000;
  width:50%;
  height: 50%;
-webkit-transform: translateX(-50%) translateY(-50%);
-moz-transform: translateX(-50%) translateY(-50%);
-ms-transform: translateX(-50%) translateY(-50%);
transform: translateX(-50%) translateY(-50%);
}

.responsive-imgh {
	heigth:100%;
	width:auto;
}
.responsive-imgw {
	width:100%;
	heigth:auto;
}
.responsive-imgwh {
	max-width:100%;
	max-height:100%;
}
.responsive-inner {
	position:absolute;
	height:100%;
	width:100%;
	text-align:center;
}
.responsive-outer {
	position:relative;
	padding-bottom:67%;
	width:100%;
}
</style>
</head>

<body style="width:100%;">
<div style="display:none">
<h1 style="font-family:微软雅黑;color:#313131">CSS响应式左右居中图片</h1>
<p>width > height型图片,  height > width型图片</p>
</div>

<div style="float:left;width:25%;">
<div id="container" style="position:relative;padding-bottom:80%;float:left;background-color:#999;">
  <p class="title">padding-bottom:20%; ---- height:100%; </p>
  <div id="outer" style="position:absolute;height:100%;width:100%;background-color:#990;">
    <div id="inner" style="height:100%;text-align:center;background-color:#900;">       
	  <img src="http://www.newynewz.com/uploads/150610/3-15061019404H56.jpg" style="max-width:100%;max-height:100%;" alt="Responsive image" />
    </div>
  </div>
</div>
</div>

<div style="float:left;width:30%;">
<div id="container" style="position:relative;padding-bottom:80%;background-color:#899;">
  <p class="title">padding-bottom:20%; ---- height:100%; </p>
  <div id="outer" style="position:absolute;height:100%;width:100%;background-color:#890;">
    <div id="inner" style="height:100%;text-align:center;background-color:#800;">       
	  <img class="center" src="http://pic3.zhongsou.com/image/380f1c36f4a226fadf0.jpg" style="max-width:100%;max-height:100%;" alt="Responsive image" />
    </div>
  </div>
</div>
</div>

<div style="float:left;width:30%;">
<div id="container" style="position:relative;height:100%;background-color:#799;">
  <div id="outer" style="position:relative;padding-bottom:67%;width:100%;background-color:#790;">
    <div id="inner" style="position:absolute;height:100%;width:100%;text-align:center;background-color:#700;">       
	  <img src="http://pic3.zhongsou.com/image/380f1c36f4a226fadf0.jpg" style="max-width:100%;max-height:100%;" alt="Responsive image" />
    </div>
  </div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
</div>
</div>

<p style="clear:both;background-color:rgba(0,0,0,0.1);margin:0 auto;padding:0 auto;">---------------------------------------</p>
<div style="float:left;width:30%;">
  <div id="outer" class="responsive-outer" style="background-color:#790;">
    <div id="inner" class="responsive-inner" style="background-color:#700;">       
	  <img src="http://pic3.zhongsou.com/image/380f1c36f4a226fadf0.jpg" class="responsive-imgwh" alt="Responsive image" />
    </div>
  </div>
  <div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  </div>
</div>
<div style="float:left;width:30%;">
  <div id="outer" class="responsive-outer" style="background-color:#790;">
    <div id="inner" class="responsive-inner" style="background-color:#700;">       
	  <img src="http://www.newynewz.com/uploads/150610/3-15061019404H56.jpg" class="responsive-imgwh" alt="Responsive image" />
    </div>
  </div>
  <div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
	  <div style="position:relative;display:block;"><p class="title">height:400px; ---- height:100%; </p></div>
  </div>
</div>

<div style="float:left;width:30%;">
<div id="container" style="position:relative;width:400px;height:400px;background-color:#699;">
  <p class="title">height:400px; ---- margin-top:10%; </p>
  <div id="outer" style="position:absolute;margin-top:10%;width:100%;background-color:#690;">
    <div id="inner" style="height:100%;text-align:center;background-color:#600;">
	  <div class="center">
	    <img src="http://img1.pop-fashion.com/fashion/graphic/20120411/middle/B-149416.jpg" style="max-width:100%;max-height:100%;" alt="Responsive image" />
	  </div>
    </div>
  </div>
</div>
</div>

</body></html>
```