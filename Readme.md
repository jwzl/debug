# 1. 持续采集视频流
```
udevadm info -a -n /dev/video4

 v4l2-ctl -d /dev/video2 -c sensor_mode=1,trig_pin=0xffff0007
 
v4l2-ctl -d /dev/video0 \
    --stream-mmap \
    --stream-count=0 --verbose
```
## fsync
```
v4l2-ctl -d /dev/video0 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
v4l2-ctl -d /dev/video1 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2 
v4l2-ctl -d /dev/video2 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
v4l2-ctl -d /dev/video3 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
v4l2-ctl -d /dev/video4 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
v4l2-ctl -d /dev/video5 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
v4l2-ctl -d /dev/video6 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
v4l2-ctl -d /dev/video7 -c sensor_mode=2,trig_pin=0x00020007,trig_mode=2
```
**ZEDX必须，先启动 TSC(打开 /dev/cdi_tsc 并写入 ON),再 STREAMON**


# 2. 判断pinmux 引脚是不是被内核占用？ 
```
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -iE "paa4|paa7|pbb2"
```
-E (--extended-regexp)：使用扩展正则表达式（Extended Regular Expressions, ERE）

# 3. grep -B5 -A40 xxx 

1. -B5 (--before-context=5)：打印前置上下文

    含义：B 代表 Before（之前）。-B5 表示打印匹配行前面（上方）的 5 行内容。

    作用：帮你了解在触发这个关键字之前，系统或程序做了什么铺垫。

2. -A40 (--after-context=40)：打印后置上下文

    含义：A 代表 After（之后）。-A40 表示打印匹配行后面（下方）的 40 行内容。

    作用：在排查故障时非常关键，因为很多错误或日志触发后，紧接着会有长达数十行的异常堆栈信息（Stack Trace）、错误原因、Dump 数据或后续处理日志。
    
    
# 3. install CUDA dev
```
apt install nvidia-cuda-dev
```

# 4. wlan
**FME164Q 不支持蓝牙，因为它的蓝牙接口是UART**
```
echo wlan | sudo tee /etc/modules-load.d/wlan.conf
echo "options wlan country_code=CN" | sudo tee /etc/modprobe.d/wlan.conf
```

# 5. Enable VI tracing logs.
```bash
modprobe rtcpu_debug
echo 1 > /sys/kernel/debug/tracing/tracing_on
echo 30720 > /sys/kernel/debug/tracing/buffer_size_kb
echo 1 > /sys/kernel/debug/tracing/events/tegra_rtcpu/enable
echo 1 > /sys/kernel/debug/tracing/events/freertos/enable
echo 2 > /sys/kernel/debug/camrtc/log-level
echo > /sys/kernel/debug/tracing/trace
cat /sys/kernel/debug/tracing/trace
```
