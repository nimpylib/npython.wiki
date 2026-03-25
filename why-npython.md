
## CPython does not good in:...
> most of them are due to C history...

- seldom uses enum, only int are used to represent status and so on (magic number like 0, 1, 2 are every where)
- is a monorepo, (I mean it includes many common logic and reinvent many wheels by hand
  while it's not possible for users to use it beyond CPython).
  But for nimpylib/npython, you can use only part of APIs without including others unnecessarily,
  for example, using format only requires [`pyformats`](https://pyformats.nimpylib.org/)

## why not rustpython

rustpython is surely much more complete and more popular.

but I'd like to say no to it just due to its using Rust.

After tasting the sweet and relaxation of Nim's ORC Memory Management(MM),
it's too uncomfortable to switch to use explicited-marked ARC.

Another main reason is Rust's macro lack the same power as Nim's

In short, for product usage, use RustPython for no hesitation,
for hobby reasons, you'll have fun with NPython.

## Why npython

So I also want npython helps bring more ecosystem to Nim (like pylib is porting
python API to pure Nim)  (I myself think Nim lack many libs)

Also, thanks to Nim's multiply backends, npython targets not only native platforms like C/C++,
but also JavaScript (like https://play.nimpylib.org) as well as WebAssembly.

