What is KNN? 
--- 
KNN分类算法（K-Nearest-Neighbors Classification），又叫K近邻算法，是一个概念极其简单，而分类效果又很优秀的分类算法。
  
他的核心思想就是，要确定测试样本属于哪一类，就寻找所有训练样本中与该测试样本“距离”最近的前K个样本，然后看这K个样本大部分属于哪一类，那么就认为这个测试样本也属于哪一类。简单的说就是让最相似的K个样本来投票决定。
  
这里所说的距离，一般最常用的就是多维空间的欧式距离。这里的维度指特征维度，即样本有几个特征就属于几维。pervised learning . 
   
通常会把训练数据构建成K-D Tree， 搜索速度高达O（D*log（N））  
注意点：      
1、KNeighborsClassifier可以设置3种算法：‘brute’，‘kd_tree’，‘ball_tree’。如果不知道用哪个好，设置‘auto’让KNeighborsClassifier自己根据输入去决定。  
2、注意统计准确率时，分类器的score返回的是计算正确的比例，而不是R2。R2一般应用于回归问题。on parametric  and instance-based     
  
kd树  
实数数据  欧式距离  
分类或者二进制数据  汉明距离  
回归问题  预测值的平均值  
分类问题  普通类  
实例算法  竞争学习逻辑  
