# O_APPEND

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

Quoting from open(2)'s man page:

> O_APPEND
>
> The file is opened in append mode.  Before  each  write(2),  the file  offset  is  positioned  at the end of the file, as if with lseek(2).  The modification of the file offset and the write operation are performed as a single atomic step.

The problem is that if a file is opened in append mode, kernel will ignore the file offset associated with the file descriptor, always writes to the end of file. Another thing you may notice is the last read did succeed reading from the beginning.

So we learned that no matter which mode a file is opened in, you can always seek it's offset and read correct data from that position. But if it's in append mode, even if the API does take a tempting offset argument, writing will not be affected by file offset.

Another trap with append mode is it's file offset before any writes:
```bash
$ echo hello > file
$ python -q
>>> f = open('file', 'a')
>>> f.tell()
6
>>> 
$ evcxr # a Rust shell
Welcome to evcxr. For help, type :help
>> use std::fs::*;
>> use std::io::*;
>> let mut f = OpenOptions::new().append(true).open("file").unwrap();
>> f.seek(SeekFrom::Current(0)).unwrap()
0
>> 
```

There are some differences between the append mode of Rust and Python. That's because Python does an extra seeking for you when opening.

Quoting from [Lib/_pyio.py](https://github.com/python/cpython/blob/96ce22706735779cf8cc46eaaa5ac61359364b5a/Lib/_pyio.py#L1577-L1581):
```python
# For consistent behaviour, we explicitly seek to the
# end of file (otherwise, it might be done only on the
# first write()).
try:
    os.lseek(fd, 0, SEEK_END)
except OSError as e:
    # ...
```