the init system is a small shell file at /etc/init

it fist loads drivers from /system/drivers/modprobe, in the order dictated by the leading number

then it executes scripts from /system/scripts/, also in the order dictated by the leading digit, plus 50 milliseconds of delay

finally it executes services from /system/services/, also in the order dictated by the leading digit.
services can crash up to 10 times before being disabled