The speed comparison is performed with jslinux (http://bellard.org/jslinux/) and v86 (http://copy.sh/v24/)

Following commands where used to test the speed. bzip2 is not available on v86.

  * dd if=/dev/urandom of=file bs=1M count=1
  * gzip file
  * bzip2 file

![Benchmark](http://jor1k.com/images/benchmark.png)