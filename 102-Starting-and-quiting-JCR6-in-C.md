# Starting and quitting JCR6 in C

When you start up your own program just put `jcr6_init();` somewhere at the top and all base drivers will be loaded. Other drivers for other file formats JCR6 can read or compression storages can be loaded after that, and reading to a JCR6 file can then also be done.

Before your program quits it'll be wise to put in `jcr6_dispose();` and this will unload all drivers jcr6 used and free the memory they required. Please note this will NOT free the memory taken up by the resources loaded with `jcr6_Dir()`. You will need to dispose them yourself with `jcr6_free(<pointer to resource>);`

A quick overview of how a program using JCR6 can look:
~~~C
#include "jcr6.h" // change this line according to where you located jcr6.h

int main(void){
  jcr6_init();
  jcr6_TDir mydir = jcr6_Dir("myjcrfile.jcr");
  ......... code .....
  jcr6_free(mydir);
  jcr6_dispose();
  return 0;
}
~~~