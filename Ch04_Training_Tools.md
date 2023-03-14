# 第4章 開源模型訓練工具

## 4.1 AI工作流程
### 4.1.1 問題定義
### 4.1.2 建立模型

模型動物園：
* [Model Zoo](https://modelzoo.co/) 
* [Intel OpenVINO Toolkit (Github) - Open Model Zoo repository](https://github.com/openvinotoolkit/open_model_zoo)
    * Intel Pre-Trained Models
    * Public Pre-Trained Models
* [ONNX Model Zoo](https://github.com/onnx/models/)
* [Google TensorFlow Model Garden](https://github.com/tensorflow/models)
* [Kaggle - Models](https://www.kaggle.com/models)
* [Papers with code - Methods](https://paperswithcode.com/methods)
* [Roboflow - Models](https://roboflow.com/models)
* [機器之心 - 算法](https://sota.jiqizhixin.com/models/list?activeKey=method)

### 4.1.3 訓練調參
### 4.1.4 佈署推論

## 4.2 常見模型算法
### 4.2.1 影像分類
### 4.2.2 物件偵測

YOLO相關論文及連結：  
* [YOLOV1(CVPR 2016)](https://pjreddie.com/media/files/papers/yolo_1.pdf)
* [YOLOV2(CVPR 2017)](https://pjreddie.com/media/files/papers/YOLO9000.pdf)
* [YOLOV3(Arxiv 2018)](https://pjreddie.com/media/files/papers/YOLOv3.pdf)
* [YOLOV4(Arxiv 2020)](https://arxiv.org/pdf/2004.10934.pdf)
* [YOLOV5(Ultralytics 2021)](https://github.com/ultralytics/yoloV5)
* [YOLOV6(Meituan 2022)](https://github.com/meituan/YOLOv6)
* [YOLOV7(Arxiv2022/CVPR2023)](https://arxiv.org/abs/2207.02696)
* [YOLOV8(Ultralytics 2022)](https://github.com/ultralytics/ultralytics)

### 4.2.3 語義/實例分割
### 4.2.4 其它

## 4.3 開源訓練工具
### 4.3.1 Google Colab
### 4.3.2 Jupyter Notebook

欲直接執行Github中 \*.ipynb 程式在Google Colab上的方式如下：
* 要先於瀏覽器中登錄Google帳號才使用Colab
* 一般於Github中 \*.ipynb 名稱多半為 https://**github.com**/使用者名稱/專案名稱/blob/main/子目錄名稱/*.ipynb
* 將其改成下列型式即可直接啟動運行 https://**colab.research.google.com/github**/使用者名稱/專案名稱/blob/main/子目錄名稱/*.ipynb

### 4.3.3 PyTorch & OpenCV

OpenCV (Python) 參考範例：
* [【課程簡報】20210326_東南資科_創新應用實務02_OpenCV初體驗](http://omnixri.blogspot.com/2021/03/2021032602opencv.html)
* [【課程簡報】20210409_東南資科_創新應用實務03_OpenCV彩色影像處理](https://omnixri.blogspot.com/2021/04/2021040903opencv.html)
* [東南資科_創新應用實務_OpenCV範例源碼](https://github.com/OmniXRI/tnu_opencv)

延伸閱讀：
* [如何在Colab上顯示雲端硬碟(Google Drive)上的影像和視頻(含範例程式)](https://omnixri.blogspot.com/2020/12/colabgoogle-drive.html)
* [OpenVINO與OpenCV搭配─幹電腦視覺的活一點都不累](https://omnixri.blogspot.com/2019/11/openvinoopencv.html)

### 4.3.4 ONNX

## 4.4 影像分類範例
完整範例程式：https://github.com/OmniXRI/NTUST_Colab_PyTorch_Classification

### 4.4.1 自定義模型訓練
Colab範例直接運行網址：  
https://colab.research.google.com/github/OmniXRI/NTUST_Colab_PyTorch_Classification/blob/main/20201218_PyTorch_Classification_training.ipynb

### 4.4.2 自定義模型推論
Colab範例直接運行網址：  
https://colab.research.google.com/github/OmniXRI/NTUST_Colab_PyTorch_Classification/blob/main/20201218_PyTorch_Classification_Inference.ipynb

### 4.4.3 模型儲存與還原

### 4.4.4 預訓練模型推論
Colab範例直接運行網址：  
https://colab.research.google.com/github/OmniXRI/NTUST_Colab_PyTorch_Classification/blob/main/20201218_PyTorch_Classification_Pretrained_Inference.ipynb

## 參考文獻
* [A Survey of the Recent Architectures of Deep Convolutional Neural Networks](https://arxiv.org/abs/1901.06032)
* [Benchmark Analysis of Representative Deep Neural Network Architectures](https://arxiv.org/abs/1810.00736)
* [Deep Learning for Generic Object Detection: A Survey](https://arxiv.org/abs/1809.02165)
* [A Survey on Deep Learning-based Architectures for Semantic Segmentation on 2D images](https://arxiv.org/abs/1912.10230)
* [使用Google Colaboratory免費資源學AI，正是時候！](http://omnixri.blogspot.com/2018/06/makeraigoogle-colaboratoryai.html)
* [利用「深度學習」模型進行影像二元分類_簡報分享](http://omnixri.blogspot.com/2018/07/ai.html)
* [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
* [OpenCV Online Documentation (4.4.0)](https://docs.opencv.org/4.4.0/)
* [如何在樹莓派上用Python玩轉開源電腦視覺工具OpenCV](http://omnixri.blogspot.com/2020/09/20200905tcnpythonopencv.html)


