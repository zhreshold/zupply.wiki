## Filesystem utility functions
Filesystem functions are temporary workaround since boost::filesystem is only a proposal to c++11.

I put filesystem related stuff in two sub-namespaces, zz::os, zz::fs.

The rationale behind that is to separate OS dependent codes and higher abstract codes. 

##### Thus zz::os contains low-level functions such as
- os::is_file(...): check file existence
- os::is_directory(...): check directory existence
- os::create_directory(...): create directory
- os::create_directory_recursive(...): make sure create directory such as /tmp/tmp2/tmp3, even if /tmp does not exist. It will traverse through top-to-bottom, do all the check for you.
- os::endl(): OS dependent new line character, for poxis system, "\n", for windows, "\r\n".
- os::current_working_directory(): get cwd in portable way.
- os::absolute_path() and os::normalize_path: get absolute/normalized path.
- os::remove_dir/os::remove_file/os::remove_all: delete dir/files, recursively or not.
- A lot more...

Please check the full documentation [here](http://zhreshold.github.io/zupply/namespacezz_1_1os.html).


##### zz::fs has higher level class which has uniform behaviors cross-platform.
- **fs::FileEditor**: class that can read/write file.
- **fs::FileReader**: class that can read file only.
- fs::Directory: class to handle directories and sub-directories, for example, provide a iterator to go through every sub-dir and file in a root folder. It's under-construction now.

Usually in c++, if you want to create a file, e.g. /tmp/log/output.txt, you have to:
```c++
// create /tmp/log directory
#if windows
    int status = CreateDirectory("/tmp/log"); 
    // or int s = _mkdir("/tmp/log");
    // or int s =_wmkdir(L"/tmp/log"); if the path is unicode encoded.
#elif linux
    int r = mkdir("/tmp/log");
#elif macos
    ...
#elif xxx
    ...
#endif
// if /tmp does not exist, you have to create /tmp first. What if a more complicated path?
// there is so much work you should do here

// okay, suppose directory created, create a fstream then
std::ofstream fs("/tmp/log/output.txt");
// check open status
if (!fs.is_open()) retry or report error??
// write 
fs << "your msg" << std::endl;
```

You have to consider so much things in such a simple case, however, with FileEditor:
```c++
fs::FileEditor fe("/tmp/log/output.txt", true, 5, 10); // retry 5 times every 10ms if failed to open
if (!fe.is_open()) error_handler(); // If still fail to open, something is wrong
fe << "your msg" << os::endl();
```
Done. 

FileEditor and FileReader support unicode strings, so you can use it to open and write non-ASCII files.