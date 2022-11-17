### Install Anaconda
Select Installation Type : 'just me' \
Anaconda Install Location : Anywhere you want, doesn't have to be on C drive \
Advanved Installation Options : \
![image](https://user-images.githubusercontent.com/56321690/202285992-e6f95310-7aa7-4997-a186-059bd7886b8d.png)


### Clone yolov7 Repo 
Run `git clone https://github.com/FlyerJB/YOLOv7-RoboMaster.git` on your command prompt to some dir under C:/ drive or your OS drive to avoid Enviornment failure \
    
### Make Conda Environment
Open Conda Command Prompt with Admin Right \
Cd into yolov7 dir with `cd <where you clone your yolov7>` \
And craete Conda Environment
`Conda Create -n <The Name You Like> Python3.9` 

![image](https://user-images.githubusercontent.com/56321690/202287922-1a6b9a71-49ef-4d40-b759-ec4ddd641317.png)

### pip install required packages
Option 1 : Install yolov7 for training on CPU \
pip install -r requirements.txt

Option 2 : Install yolov7 for training on RTX GPU \
pip install -r requirement_nv_gpu.txt

### Validate Cuda Installation ( required for nv_gpu training )
Run `python` or `python3` or `py` to run python \
Run `import torch` \
Run `torch.cuda_is_available()` \
If it returns `True`, it means CUDA is successfully install on your device with Pytorch. 
