3.4.1 R 上机练习

* 熟悉anscombe数据

* 计算anscombe数据所有变量的均值方差，并绘制每个变量的频数分布图、盒形图、以及每组变量的散点图（x1y1,x2y2,…
___________
anscombe  
str(anscombe)#x1-x4,y1-y4  
m<-apply(anscombe,2,mean)  
#计算行的均值  
x<-apply(anscombe,1,mean)  
#计算列的均值  
v<-apply(anscombe,1,var)  
hist(anscombe$x1)  
#hist直方图📊  
#hist（x，breaks=3） 如果是这样，breaks表示直方图的组距

plot(anscombe$x1,anscombe$y1)  
plot(anscombe$x2,anscombe$y2)  
plot(anscombe$x3,anscombe$y3)  
plot(anscombe$x4,anscombe$y4)  
#思考，如何转变数据结构使得可以使用下面伪代码方法  
plot(x,y,by=group)

?anscombe 
#思考如何把四张图画在一张图里面

View(anscombe)
________
http://rokia.org/DataAnalysis/IntroductR.html