## 1. Droplet 关机、创建快照

① 在创建快照之前，我们需要先将被墙的 vps 关机，以免在备份过程中出现数据损坏的问题

![img](https://ws1.sinaimg.cn/large/005YWgzely1ftqvy1hkftj311h0g4tb1.jpg)

② 在 **Snapshots** 下单击 **Take a Snapshot** 创建快照，喝杯茶等一会儿

![img](https://ws1.sinaimg.cn/large/005YWgzely1ftqwc9ri6sj311i0gxad8.jpg)

③ 完成后在 **More** 选项中执行 **Add to Region** 选择新的机房，注意不能选择原来的机房，否则不能获得新 IP

![img](https://ws1.sinaimg.cn/large/005YWgzely1ftqwswkiu5j30uy0d5wfq.jpg)

## 2. 创建新的 Droplet

① 在此快照上直接创建 **Droplet**

![img](https://ws1.sinaimg.cn/large/005YWgzely1ftqystjxi0j30ut0dcgmf.jpg)

② 选择之前创建的快照

![img](https://ws1.sinaimg.cn/large/005YWgzely1ftqywzda8cj30gw0akgm1.jpg)

③ 新 Droplet 创建完成后记得删除之前的快照，要不还要为这个花钱！！