# 演算經

定理: 所有的演算都可以由《&, |, !  位元運算 + if goto》 完成 ...

證明：

```
while (cond) {                  if (!cond) goto NEXT
...                   =>           ...
}
                           NEXT: 
```

