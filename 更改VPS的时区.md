### 修改VPS显示为中国时区并对时

```
rm -rf /etc/localtime    #先删除默认的时区设置
ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime    #替换上海/北京作为默认
```

### 查看vps系统时间

```
date -R
```