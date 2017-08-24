# do {...} while(0)  
[link1](http://www.spongeliu.com/415.html)  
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
