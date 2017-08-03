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
