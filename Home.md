# Number 数据类型  
0o123 // 八进制    
123 // 十进制  
0x123 // 十六进制
## 值的范围  
#### Number.MIN_VALUE Number.MAC_VALUE  
#### Infinity -Infinity  
#### isFinity(12312) // 取值范围是否在最大值最小值之间  
## NaN 不是数值  
0相除会返回NaN  
（非0 非NaN）/0 + — Infinity  
涉及NaN的操作都是返回NaN  
### isNaN() 判断是不是不是NaN 
尝试转化为数字 
首先valueOf()，再确认是否可以转化为数值。如果不能，再调用toString() 方法，并测试其返回值
## 数值转换 
### Number()
| 数据类型 | 转换的后的值 |
|---- | ---- |
| 布尔值| ture 1 false 0 |
| 数值 | 直接返回  |
| null | 0 |
| undefined | NaN |
| 字符串 | 见下表 |

| 字符串类型 | 转化后的值 |
| ---- | ---- |
| 包含数值字符 | 十进制 |
| 包含有效浮点数 | 浮点数 |
| 有效十六进制数 | 十进制 |
| 空字符串 | 0 |
| 字符串中包含初上述的其他字符 | NaN |

### parseInt()
### parseFloat()
