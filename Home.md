Welcome to the yolact_ros wiki!(eruvae version)

Start with Yolo Ros Image Docker

Install ananconda
Follow step from jhforstudy or https://github.com/choonghyun-park/Object-Tracking-with-YOLACT
git clone yolact

follow eruvae about opencv and catkin_make, adjust your python version (you may add another package you need berfore catkin_make)

. Modify yolact.py line 490
[출처] [Yolact custom dataset으로 트레이닝하기](https://blog.naver.com/9503090_/221997846581)|작성자 [mina](https://blog.naver.com/9503090_)

`self . load_state_dict ( state_dict , strict = False )`

Edit training command

`! python train . py -- config = yolact_resnet50_config -- resume = weights / resnet50 - 19 c8e357 . pth -- start_iter = 0`

Copy yolact content to yolact ros directory /opencv_ws/src/yolact_ros/scripts/yolact


Edit roslaunch to subscribe to suitable image topic