# jcr6.h Globals

These are global variables reserved for JCR6 which you can read and modify in order to either get information from JCR6 or to configure JCR6


### extern bool jcr6_autodel;

No function yet. It may even be removed in the final version.

### extern bool jcr6_yell;

By default set to "true" and when set to "true" it will display errors and warnings on the standard console whenever they happen.

### extern bool jcr6_crash;

When set to "true" (which is the default value), your program will immediately end when errors pop up.  

### extern bool jcr6_chat;

When set to "true" (default is false), all debug data will be dumped on the standard console. Unless you really wanna get into the deep of JCR6, I recommend to ignore the existence of this variable.

### extern char * jcr6_error;

Only meant for reading. When an error has occurred (and you've set jcr6_crash to false), this variable will contain the error as a string. This can help you to set up a proper error handler.

### extern char * jcr6_recas;

If you have a real need to, whenever you used jcr6_Recognize() or jcr6_Dir() this variable will contain the name of the used directory driver as a string. When you only use this for JCR6 files it will then contain "JCR6".

### extern jcr6_TDirDriver jcr6_recdrv;

And this variable will contain the driver whenever you used jcr6_Recognize() or jcr6_Dir().
Unless you know what you are doing I recommend to leave this variable alone.
