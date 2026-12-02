# ARallBluetooth
AR系列全系蓝牙驱动

基于MT7922BLT的intel全系列蓝牙驱动，仿冒BCM

蓝牙总览：https://github.com/angus666888/Bluetooth-guide.git

未经测试，基于MT7922开发，适配全系列AR网卡，可以提交log

{
  echo "=== KEXT ==="
  kmutil showloaded --list-only 2>/dev/null | grep -iE "ARallBluetooth|Bluetooth" || kextstat | grep -iE "ARallBluetooth|Bluetooth"
  echo "=== USB VID/PID & ARallBluetooth 状态 ==="
  ioreg -r -c IOUSBHostDevice -l | grep -E "USB Product Name|USB Vendor Name|idVendor|idProduct|bcdDevice|ARallBluetooth|FirmwareStatus|LastFirmwareError"
  echo "=== 内核驱动日志 (最近 30 分钟) ==="
  log show --last 30m --predicate 'eventMessage CONTAINS "ARallBluetooth" OR senderImagePath CONTAINS "ARallBluetooth"' --style compact
  echo "=== 系统蓝牙状态 & bluetoothd ==="
  system_profiler SPBluetoothDataType
  log show --last 10m --predicate 'process == "bluetoothd" OR subsystem == "com.apple.bluetooth"' --style compact | tail -n 120
} > ~/Desktop/arbt_log.txt && echo "已导出到 ~/Desktop/arbt_log.txt"
