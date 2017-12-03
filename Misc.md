# do {...} while(0)  
[link1](http://www.spongeliu.com/415.html)  
* 辅助定义复杂的宏，避免引用的时候出错
* 避免使用goto对程序流进行统一的控制
* 避免空宏引起的warning

[link2](https://stackoverflow.com/questions/9495962/why-use-do-while-0-in-macro-definition)
# doubly linked list
[C code](http://isis.poly.edu/kulesh/stuff/src/list.tgz)
```c
struct list_head {
    struct list_head *next;
    struct list_head *prev;
};

#define LIST_HEAD_INIT(head) {&(head), &(head)}

void list_add(struct list_head *new, struct list_head *head)
{
    new->next = head->next;
    new->prev = head;
    head->next->prev = new;
    head->next = new;
}

void list_del(struct list_head *entry)
{
    entry->next->prev = entry->prev;
    entry->prev->next = entry->next;
}

int list_empty(struct list_head *head)
{
    return head->next == head;
}

#define list_for_each(pos, head) \
    for (pos = (head)->next; pos != (head); pos = pos->next)

/**
 * list_for_each_safe - iterate over a list safe against removal of list entry
 * @pos:    the &struct list_head to use as a loop cursor.
 * @n:      another &struct list_head to use as temporary storage
 * @head:   the head for your list.
 * 意图就是用n保存一个指向下一个元素的指针，这样当前元素里的指针变化不会影响对下一个元素的指针
 */
#define list_for_each_safe(pos, n, head) \
    for (pos = (head)->next, n = pos->next; pos != (head); \
            pos = n, n = pos->next);

```
# 结构内成员偏移
```C
(unsigned long)(&((type *)0)->member)
```
Example:
```C
#define list_entry(ptr, type, member) \
	((type *)((char *)(ptr)-(unsigned long)(&((type *)0)->member)))
```
# MX25U12835F (128Mb (16MB))
Program command is executed on bytes, word or page (256 Bytes) basis.
* Byte Program Time is between 12us (Typ.) and 30us (Max.)
* Page Program Time is between 1.2ms and 3ms
* Program command can be suspended/resumed to perform a read. Suspend command shall be explicitly performed.

Erase command is executed on sector (4 KB), block (32KB) or large block (64KB) or whole chip basis
* Sector Erase Cycle Time is between 60ms and 200ms
* Erase command can be suspended/resumed to perform a read. Suspend command shall be explicitly performed.
Erase/Program Cycle is 100k cycles
# C Clear/Mask Bits
```C
// To clear all bits from the most significant bit through i (inclusive), we do:
int clearMSBthroughI(int num, int i) {
    int mask = (1 << i) - 1;
    return num & mask;
}

// To clear all bits from i through 0 (inclusive), we do:
int clearBitsIthrough0(int num, int i) {
    int mask = ~(((1 << (i+1)) - 1);
    return num & mask;
}

// To clear all bits from m (incl.), n bits total:
int clearBits(int num, int m, int n) {
    int mask = ~(((1 << n) - 1) << m);
    return num & mask;
}
```
# C Malloc/Free Aligned Memory
**uintptr_t**: In C99, it is defined as "an unsigned integer type with the property that any valid pointer to void can be converted to this type, then converted back to pointer to void, and the result will compare equal to the original pointer".
```C
#include <stdlib.h>
#include <stdint.h>	// required for uintptr_t

#define ALIGN	(64)	// can also be 16, 32, 64, etc.

void *malloc64(int n)
{
	void *mallocedMem = malloc(n + (ALIGN - 1) + sizeof(void *));
	if (!mallocedMem)
		return NULL;
	void *alignedMem = (void *)(((uintptr_t)mallocedMem + (ALIGN - 1) + sizeof(void *)) & ~(ALIGN - 1));
	((void **)alignedMem)[-1] = mallocedMem;

	return alignedMem;
}

void free64(void *p)
{
	free(((void **)p)[-1]);
}
```
# FLASH
NOR reads slightly faster than NAND  
NAND writes MUCH faster than NOR  
NAND erases much faster than NOR (4msec vs. 5 sec)  
Most writes must be preceded by an erase operation   
NAND has smaller erase units for fewer erases in less time  
NOR is memory mapped  
NAND is I/O mapped   
NOR is an XIP device  
NAND is accessed in bursts of 512 bytes  
NAND is available from 8MB to 128MB  
NOR is available from 1MB to 16MB  
32MB NAND is about half the size of 16MB NOR  
NAND is better priced  
NOR provides a good solution in low capacities 1MB to 4MB  
NAND has more than 10 times the life span of NOR  
All flash suffers from bit-flipping issues  
NAND suffers more from bit-f  
lipping and requires EDC/ECC  
NAND usually has some bad blocks randomly scattered throughout  
NOR has a standard memory interface  
NAND is an I/O device and requires a relatively complicated driver for any operation  
Using NAND requires bad block handling  
Using NAND requires implementing Error Detection/Correction Code (EDC/ECC)  
Reading from NOR requires no driver  
Raw NAND has limited software support  
* P/E cycle, Wear Leveling, write amplification (garbage collection caused)  
* [NAND vs NOR](http://www.csd.uoc.gr/~hy428/reading/M-Systems_NANDvsNOR.pdf)
