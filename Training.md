## Training

With GPU training

``` shell
# train p6 models
python train.py --workers 1 --device 0 --batch-size 8 --img 640 640 --data data/tut3_data.yaml --hyp data/hyp.scratch.custom.yaml --cfg cfg/training/yolov7-tut3.yaml --name yolov7-tut3 --weights yolov7.pt
```
With CPU training

``` shell
# train p6 models
python train.py --workers 8 --device CPU --batch-size 8 --img 640 640 --data data/tut3_data.yaml --hyp data/hyp.scratch.custom.yaml --cfg cfg/training/yolov7-tut3.yaml --name yolov7-tut3 --weights yolov7.pt
```