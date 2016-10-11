# Machine Learning Projects
Repository for projects on Machine Learning implemented as a part of Graduate coursework. The projects are open ended questions - implemented in Python within 2-week time frame.  

## k-NN Prototype Selection
Implemented image classifier for MNIST dataset using 1-Nearest Neighbor algorithm. The training set comprises of 60,000 data points and 1NN classification operates at O(n^2) complexity evaluating the euclidean distance of each test data point from every data point in training data set. Since the performance of this approach is heavily limited by the size of training data - Prototype selection is performed to statistically reduce the size of training data set to improve execution time with minimal degradation in classifier accuracy. 

Chart below shows the error rate for various prototype selection algorithms implemented. 
![Error Rate](https://docs.google.com/spreadsheets/d/1PCphVx2WMUqi_Tnvh0S3Lth-bA0txG4CqllCCU28DcI/pubchart?oid=1886985911&format=interactive)     

