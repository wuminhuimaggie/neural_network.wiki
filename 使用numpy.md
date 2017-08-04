1. numpy基本数据类型  
 ```import numpy as np  ```  
 ```array = np.array([1, 2, 3], dtype=np.uint8)```
2. 快速创建矩阵  
  ```mat1 = np.zeros((2, 3))```  
  ```nd = np.zeros((1, 2, 3, 4))```    
  ```print nd.shape```  
  ```print nd.size```  
3. 标准矩阵运算  
*  标量与矩阵相乘  
  ```scalar = 2```  
  ```mat = np.ones((2, 3))```  
  ```mat1 = scalar * mat```  
*  矩阵转置  
  ```mat = np.zeros((2, 3))``` 
  ```tmat = mat.T```  
*  矩阵相加  
  ```mat1 = np.array([[1, 2],[3, 4]]])```  
  ```mat2 = np.array([[1, 0], [0, 1]])```  
  ```mat3 = mat1 + mat2```  
*  矩阵乘法  
  ```mat1 = np.array([[1, 2],[3, 4]]])```  
  ```mat2 = np.array([[5, 6], [7, 8]])```  
  ```mat3 = mat1.dot(mat2)```  
*  矩阵对应元素相乘    
  `mat1 = np.array([[1, 2], [3, 4]])`   
  `mat2 = np.array([[5, 6], [7, 8]])`    
  `mat = mat1 * mat2` 
*  标量和矩阵相加 
  ```scalar = 2 ```  
  ```mat = np.array([[1, 2], [3, 4]]) ```  
  ```mat1 = scalar + mat```   
*  操纵高维矩阵的纬度  
  `mat = np.zeros((1, 2, 3))`  
  `tmat = mat.transpose(0, 2, 1)`  
PS: ndarray.T只能完全翻转，但transpose可以对原本矩阵的纬度重新排列
*  拓宽操作  
  `mat = np.zeros((3, 2))`  
  `vec = np.array([[1],[2], [3]])`  
  `mat1 = mat + vec` 
*  生成随机数据   
  `rannum = np.random.randn(5, 10)   ` #正太分布  
  np.random.shuffle(l) #随机打乱
*  对矩阵求和    
  `a = np.random.randn(3, 2)`  
  `print np.sum(a)`   
*  轴（axis) - 对一个矩阵进行操作时，所执行的方向   
  `a = np.ones(3, 2)`   
  `np.sum(a, axis=0) # 对每一列求和`   
  `np.sum(a, axis=1) # 对每一行求和`  
*  e 的指数 
   `a = np.random.randn(3, 2)`  
   `np.exp(a)`  
*  一个数组最大元素的下标  
  `a = [1, 2, 3, 4, 3, 2, 1] `   
  `np.argmax(a)` 

4. numpy.vectorize
   将一个函数能接受一个数组的数据，并且一个一个处理，本质上是调用for来处理数组的每一个数据
   >>> def myfunc(a, b):  
   ...     "Return a-b if a>b, otherwise return a+b"  
   ...     if a > b:  
   ...         return a - b  
   ...     else:  
   ...         return a + b  
   >>> vfunc = np.vectorize(myfunc)  
   >>> vfunc([1, 2, 3, 4], 2)  
       array([3, 4, 1, 2])  


***

查找numpy的include和lib目录  
  $(dir $(shell python -c 'import numpy.core; print(numpy.core.__file__)'))/include  
  $(shell brew --prefix numpy)/lib  