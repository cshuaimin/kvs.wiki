# O_APPEND and random write

The first version of kvs uses a classic approach to write file: open the file in append mode and then write(2) to it. This approach works well if we only write to the end of file. However, when I switched write(2) to io_uring, weird things happened. No matter how I check the offset calculating logic, the content of the file remains random. After a lot of research and debug works, I found the reason - file is opened in append mode.

Take this example in Python:
```python
>>> f = open('file', 'a+')
>>> f.write('hello ')
6
>>> f.seek(0)  # <-
0
>>> f.write('world!')
6
>>> f.seek(0)
0
>>> f.read()
'hello world!'

```
We opened a file in append and read mode a+, wrote "hello " to it, then seeked to beginning and wrote "world!". However the file content is "hello world!" as if there's no that seeking!

Quotes from open(2)'s man page:

> O_APPEND
>
> The file is opened in append mode.  Before  each  write(2),  the file  offset  is  positioned  at the end of the file, as if with lseek(2).  The modification of the file offset and the write operation are performed as a single atomic step.

The problem is that if a file is opened in append mode, kernel will ignore the file offset associated with the file descriptor, always writes to the end of file. Another thing you may notice is the last read did succeed reading from the beginning.

So we learned that no matter which mode a file is opened in, you can always seek it's offset and read correct data from that position. But if it's in append mode, even if the API does take a tempting offset argument, writing will not be affected by file offset.