# do {...} while(0)  
[link1](http://www.spongeliu.com/415.html)  
[link2](https://stackoverflow.com/questions/9495962/why-use-do-while-0-in-macro-definition)
# doubly linked list
[C code](http://isis.poly.edu/kulesh/stuff/src/list.tgz)
# 结构内成员偏移
```C
(unsigned long)(&((type *)0)->member)
```
Example:
```C
#define list_entry(ptr, type, member) \
	((type *)((char *)(ptr)-(unsigned long)(&((type *)0)->member)))
```
