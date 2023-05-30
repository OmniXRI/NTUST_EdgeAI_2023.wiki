# 第7章 邊緣智慧案例實作

## 7.1 影像分類

[Intel OpenVINO Document](https://docs.openvino.ai/latest/index.html)  
[Intel OpenVINO Install](https://www.intel.com/content/www/us/en/developer/tools/openvino-toolkit/download.html)  
[Github - Intel Openvinotoolkit / Notebooks](https://github.com/openvinotoolkit/openvino_notebooks/wiki/Windows)  
[Github - Intel Openvinotoolkit / open_model_zoo](https://github.com/openvinotoolkit/open_model_zoo)  

OpenVINO範例來源：  
[Samples](https://docs.openvino.ai/2022.1/openvino_docs_OV_UG_Samples_Overview.html)  
[Tutorials](https://docs.openvino.ai/2022.1/tutorials.html)  
[Demos](https://docs.openvino.ai/2022.1/omz_demos.html)  
[Intel's Pre-Trained](https://docs.openvino.ai/2022.1/omz_models_group_intel.html)  
[Public Pre-Trained](https://docs.openvino.ai/2022.1/omz_models_group_public.html)  

## 7.2 物件偵測

[Overview of OpenVINO™ Toolkit Intel’s Pre-Trained Models - Object Detection Models](https://docs.openvino.ai/latest/omz_models_group_intel.html#object-detection-models)  
[Overview of OpenVINO™ Toolkit Public Pre-Trained Models - Object Detection Models](https://docs.openvino.ai/latest/omz_models_group_public.html#object-detection-models)  
[OpenVINO Tutorials - Live Object Detection with OpenVINO](https://docs.openvino.ai/latest/notebooks/401-object-detection-with-output.html)  

[Github - AlexeyAB / darknet, Yolo v4, v3 and v2 for Windows and Linux](https://github.com/AlexeyAB/Darknet)  
[Github - OmniXRI / Yolov4_Colab_User_Datasets](https://github.com/OmniXRI/Yolov4_Colab_User_Datasets)  
[Colab版Yolov4-tiny測試程式: Colab_Yolov4_Webcam_Test.ipynb](https://colab.research.google.com/github/OmniXRI/Yolov4_Colab_User_Datasets/blob/main/Colab_Yolov4_Webcam_Test.ipynb)  

[Github - OmniXRI / Yolov4-tiny_Colab_User_Datasets](https://github.com/OmniXRI/Yolov4-tiny_Colab_User_Datasets)  
[Colab版使用Yolov4-tiny(darknet)對自定義資料集進行訓練及推論: yolov4-tiny_training_test.ipynb](https://colab.research.google.com/github/OmniXRI/Yolov4-tiny_Colab_User_Datasets/blob/main/yolov4_tiny_training_test.ipynb)  
[許哲豪，如何以Google Colab及Yolov4-tiny來訓練自定義資料集─以狗臉、貓臉、人臉偵測為例](https://omnixri.blogspot.com/2021/05/google-colabyolov4-tiny.html)  

[Github - WongKinYiu / yolov7](https://github.com/WongKinYiu/yolov7)  

延伸閱讀  
[Medium - 李謦伊的閱讀筆記 / Yolo v1~v7論文解說及實作](https://medium.com/ching-i/search?q=yolo)  
[Github - open-mmlab / mmrotate, 旋轉物件偵測](https://github.com/open-mmlab/mmrotate)  
[DOTA: A Large-Scale Benchmark and Challenges for Object Detection in Aerial Images](https://captain-whu.github.io/DOTA/)

## 7.3 人臉辨識

[許哲豪，【課程簡報】Edge AI社聚#1 身份辨識防疫技術交流 ─ Edge AI人臉辨識技術剖析](https://omnixri.blogspot.com/2021/02/edge-ai1-edge-ai.html)  
[許哲豪，【開箱測試】研華科技AI人臉辨識運算智能系統](https://omnixri.blogspot.com/2020/12/ai.html)  
[National Institute of Standards and Technology (NIST), Face Recognition Vendor Test (FRVT) Ongoing](https://www.nist.gov/programs-projects/face-recognition-vendor-test-frvt-ongoing)  

## 7.4 影像分割

[Intel OpenVINO - Open Model Zoo - Intel's Pre-Trained - Semantic Segmentation Models](https://docs.openvino.ai/latest/omz_models_group_intel.html#semantic-segmentation-models)  
[Intel OpenVINO - Open Model Zoo - Intel's Pre-Trained - Instance Segmentation Models](https://docs.openvino.ai/latest/omz_models_group_intel.html#instance-segmentation-models)  

[Intel OpenVINO - Open Model Zoo - public Pre-Trained - Semantic Segmentation Models](https://docs.openvino.ai/latest/omz_models_group_public.html#segmentation-models)  
[Intel OpenVINO - Open Model Zoo - public Pre-Trained - Instance Segmentation Models](https://docs.openvino.ai/latest/omz_models_group_public.html#instance-segmentation-models)  
[Intel OpenVINO - Open Model Zoo - public Pre-Trained - 3D Semantic Segmentation Models](https://docs.openvino.ai/latest/omz_models_group_public.html#d-semantic-segmentation-models)  

[Intel OpenVINO - Open Model Zoo - demos - Image Segmentation Python* Demo](https://docs.openvino.ai/latest/omz_demos_segmentation_demo_python.html)
[Intel OpenVINO - Open Model Zoo - demos - Instance Segmentation Python* Demo](https://docs.openvino.ai/latest/omz_demos_instance_segmentation_demo_python.html)  

[Intel OpenVINO - notebooks documentation - Hello Image Segmentation](https://docs.openvino.ai/latest/notebooks/003-hello-segmentation-with-output.html)  
[Intel OpenVINO - notebooks documentation - Convert and Optimize YOLOv8 with OpenVINO (內含物件偵測和實例分割)](https://docs.openvino.ai/latest/notebooks/230-yolov8-optimization-with-output.html)  
[Intel OpenVINO - notebooks documentation - Image Background Removal with U^2-Net and OpenVINO](https://docs.openvino.ai/latest/notebooks/205-vision-background-removal-with-output.html)  
[Intel OpenVINO - notebooks documentation - Object masks from prompts with SAM and OpenVINO](https://docs.openvino.ai/latest/notebooks/237-segment-anything-with-output.html)  

延伸閱讀  
[許哲豪，【AI HUB專欄】如何建立精準標註的電腦視覺資料集](https://omnixri.blogspot.com/2020/10/ai-hub_16.html)  
[許哲豪，【OpenVINO™教學】土炮影像實例分割型智慧監控系統](https://omnixri.blogspot.com/2019/09/openvino.html)  
[Shervin Minaee etc., Image Segmentation Using Deep Learning: A Survey](https://arxiv.org/abs/2001.05566)  
[Abdul Mueed Hafiz etc., A Survey on Instance Segmentation: State of the art](https://arxiv.org/abs/2007.00047)  
[武卓，AI分割一切：用OpenVINO加速Meta SAM大模型](https://makerpro.cc/2023/05/openvino-accelerated-meta-segment-anything-model/)  

## 7.5 姿態估測

OpenVINO 範例：  
[Live Human Pose Estimation with OpenVINO](https://docs.openvino.ai/latest/notebooks/402-pose-estimation-with-output.html)  
[Human Action Recognition with OpenVINO](https://docs.openvino.ai/latest/notebooks/403-action-recognition-webcam-with-output.html)  
[OpenVINO Intel's Pre-Trained Models - Human Pose Estimation Models](https://docs.openvino.ai/latest/omz_models_group_intel.html#human-pose-estimation-models)  
[OpenVINO Public Pre-Trained Models - Human Pose Estimation Models](https://docs.openvino.ai/latest/omz_models_group_public.html#human-pose-estimation-models)  

MediaPipe 官方Colab範例：  
[物件偵測](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/object_detection/python/object_detector.ipynb)  
[影像分類](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/image_classification/python/image_classifier.ipynb)  
[影像分割](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/image_segmentation/python/image_segmentation.ipynb)  
[互動式分割](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/interactive_segmentation/python/interactive_segmenter.ipynb)  
[手勢辨識](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/gesture_recognizer/python/gesture_recognizer.ipynb)  
[手部特徵點偵測](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/hand_landmarker/python/hand_landmarker.ipynb)  
[影像相似度](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/image_embedder/python/image_embedder.ipynb)  
[人臉偵測](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/face_detector/python/face_detector.ipynb)  
[臉部特徵點](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/face_landmarker/python/%5BMediaPipe_Python_Tasks%5D_Face_Landmarker.ipynb)  
[姿態特徵點](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/pose_landmarker/python/%5BMediaPipe_Python_Tasks%5D_Pose_Landmarker.ipynb)  
[文字分類](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/text_classification/python/text_classifier.ipynb)  
[文字相似度](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/text_embedder/python/text_embedder.ipynb)  
[語系偵測](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/language_detector/python/%5BMediaPipe_Python_Tasks%5D_Language_Detector.ipynb)  
[聲音辨識](https://colab.research.google.com/github/googlesamples/mediapipe/blob/main/examples/audio_classifier/python/audio_classification.ipynb)  

[OpenVINO 姿態估測Colab範例](https://colab.research.google.com/github/OmniXRI/NTUST_EdgeAI_2023/blob/main/Ch7_Implementations/Ch7-5_Pose_Estimation/Ch7-5-1_Openvino_Pose_Estimation/OpenVINO_Pose_Estimation_on_Colab.ipynb)  
[MediaPipe 浮空手勢播放簡報Github源碼](https://github.com/OmniXRI/PPT_Gesture_Demo)  
[CMU OpenPose官網](https://github.com/CMU-Perceptual-Computing-Lab/openpose)  
[Google MediaPipe官網](https://developers.google.com/mediapipe)  

## 7.6 喚醒詞辨識

[tinyML基金會](https://www.tinyml.org/)  
[tinyML Youtube](https://www.youtube.com/@tinyML/videos)  

[Experiments with Google](https://experiments.withgoogle.com/)
[Hackster.io TinyML Projects](https://www.hackster.io/search?i=projects&q=tinyml)
[Arduino TinyML Projets](https://blog.arduino.cc/category/arduino/nano-33-ble-sense/)
[TinyML案例分享](https://hackmd.io/@OmniXRI-Jack/tinyML_porjects)

[Edge Impulse Document](https://docs.edgeimpulse.com/docs)  
[Edge Impulse Experts](https://docs.edgeimpulse.com/experts/)  
[Edge Impulse Youtube](https://www.youtube.com/@EdgeImpulse/videos)

[Seeed Studio, Xiao nRF52840 (Sense)](https://wiki.seeedstudio.com/XIAO_BLE)  

[許哲豪，爭什麼，把AI和MCU摻在一起做tinyML就對了！](https://omnixri.blogspot.com/2021/10/ithome-2021-13-arm-platforms-aimcutinyml.html)  
[許哲豪，AIoT與tinyML生態系國際發展趨勢與國產IC未來方向](https://omnixri.blogspot.com/2022/11/20221110icaiottinyml-ic.html)  
[許哲豪，MCU攜手NPU讓tinyML邁向新里程碑](https://omnixri.blogspot.com/2022/10/mcunputinyml.html)  
[許哲豪，有了TinyML加持MCU也能開始玩電腦視覺了](https://omnixri.blogspot.com/2022/12/tinymlmcu.html)  
[許哲豪，TinyML(MCU AI)系列發文](https://hackmd.io/@OmniXRI-Jack/series_articles#TinyMLMCU-AI%E7%B3%BB%E5%88%97)  

## 7.7 運動手勢辨識

[Xiao nRF52840 Sense IMU實驗完整說明](https://hackmd.io/@OmniXRI-Jack/xiao_nRF52840_sense_IMU)  

[Seeed Studio XIAO nRF52840 Sense Edge Impulse Getting Started](https://wiki.seeedstudio.com/XIAOEI/)  
[The 6-Axis IMU Usage on Seeed Studio XIAO nRF52840 Sense](https://wiki.seeedstudio.com/XIAO-BLE-Sense-IMU-Usage/)  

[Edge Impulse - Continuous motion recognition](https://docs.edgeimpulse.com/docs/tutorials/continuous-motion-recognition)  

Xiao nRF52840 Sense 相關範例：[Hackster.io Xaio nRF52840 Sense + Edge Impulse Studio Projects](https://www.hackster.io/search?q=XIAO%20nRF52840%20Sense%20Edge%20Impulse&i=projects)  

延伸閱讀：  
[許哲豪，爭什麼，把AI和MCU摻在一起做tinyML就對了！](https://omnixri.blogspot.com/2021/10/ithome-2021-13-arm-platforms-aimcutinyml.html)  
[Edge Impulse Document](https://docs.edgeimpulse.com/docs/)  
[Edge Impulse EON Tuner](https://docs.edgeimpulse.com/docs/edge-impulse-studio/eon-tuner)  
[介紹AutoML相關的知識及演算法(Youtube)](https://youtu.be/qvX7tr6TaPo)

## 參考文獻



