# 1. 持续采集视频流
```
udevadm info -a -n /dev/video4

 v4l2-ctl -d /dev/video2 -c sensor_mode=1,trig_pin=0xffff0007
 
v4l2-ctl -d /dev/video2 \
    --stream-mmap \
    --stream-count=0 --verbose
```

# 2. 判断pinmux 引脚是不是被内核占用？ 
```
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -E "paa4|paa7|pbb2"
```
