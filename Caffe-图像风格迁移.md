使用draw_net.py来绘制网络结构图  
python draw_net.py /opt/caffe/python/vgg16_train_val.prototxt ~/Desktop/vgg16.png  
在线可视化工具 http://ethereon.github.io/netscope/#/editor  

***

一个训练好的神经网络 VGG  
一张风格图像，用来计算它的风格representation  
一张内容图像，用来计算它的内容representation  
一张噪声图像，用来迭代优化  
loss函数，用来获得loss  
 

风格图像经过 VGG 的时候在每个卷积层会得到很多 feature maps, 这些 feature maps 组成一个集合 A，同样的，普通图像 p 通过 VGG 的时候也会得到很多 feature maps，这些 feature maps 组成一个集合 P，然后生成一张随机噪声图像 x（在后面的实验中，其实就是普通图像 p）, 随机噪声图像 x 通过 VGG 的时候也会生成很多 feature maps，这些 feature maps 构成集合 G 和 F 分别对应集合 A 和 P, 最终的优化函数是希望调整 x , 让随机噪声图像 x 最后看起来既保持普通图像 p 的内容, 又有一定的风格图像 a 的风格。  

Gram矩阵是计算每个通道i的feature map与每个通道j的feature map的内积。这个值可以看作代表i通道的feature map与j通道的feature map的互相关程度  
假设我们要对梵高的星空图做风格提取，在神经网络中某一层中有一个滤波器专门检测尖尖的塔顶这样的东西，另一个滤波器专门检测黑色。又有一个滤波器负责检测圆圆的东西，又有一个滤波器用来检测金黄色。  

对梵高的原图做Gram矩阵，谁的相关性会比较大呢？如上图所示，“尖尖的”和“黑色”总是一起出现的，它们的相关性比较高。而“圆圆的”和“金黄色”都是一起出现的，他们的相关性比较高。  

因此在风格转移的时候，其实也在内容图（待风格转换的图）里去寻找这种“匹配”，将尖尖的渲染为黑色（如塔尖），将圆圆的渲染为金黄色（如近圆的房顶）。如果我们承认“图像的艺术风格就是其基本形状与色彩的组合方式” ，这样一个假设，那么Gram矩阵能够表征艺术风格就是理所当然的事情了。  
