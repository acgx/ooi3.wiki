CDN的通常配置方法就不做阐述了，各家厂商基本都一样。
主要讲述OOI3的缓存规则：

***
假设你的域名为``ooi.moe``
设置三条不缓存的规则  

`/kcs/resources/image/world/ooi_moe_l.png`  
`/kcs/resources/image/world/ooi_moe_t.png`  
`/kcs/resources/image/world/ooi_moe_s.png`  

这三个图是服务器区的图片，不能设为缓存。  
以及  

`/kcsapi/*` （kcsapi下的所有文件，各家厂商表达方式不一样 有的用星号有的用[任意字符] ）