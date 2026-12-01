# Assignment 2: File and Directory Management

## Program 1: Create a File with a Hole (Sparse File)

**Question:** Create a file with a hole using file system calls.

### Source Code

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(){
    int fd;
    char a[] = "ABC";
    char b[] = "XYZ";

    fd = open("hole.txt", O_RDWR | O_CREAT | O_TRUNC, 0644);
    write(fd, a, 3);
    lseek(fd, 5, SEEK_CUR);
    write(fd, b, 3);
    close(fd);

    printf("Sparse file created\n");
    return 0;
}
```

---

## Program 2: Open a File and Sleep for 15 Seconds

**Question:** Open a file, keep it open for 15 seconds and then close it.

### Source Code

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(){
    int fd;

    fd = open("test.txt", O_RDWR | O_CREAT, 0644);
    printf("File opened\n");
    sleep(15);
    close(fd);
    printf("Process terminated\n");

    return 0;
}
```

---

## Program 3: Display Filename, Size, Type and Total Number of Files in Current Directory

**Question:** Display the filename, size, type and total number of files in the current directory.

### Source Code

```c
#include <stdio.h>
#include <dirent.h>
#include <sys/stat.h>

int main(){
    DIR *dir;
    struct dirent *entry;
    struct stat st;
    int count = 0;

    dir = opendir(".");

    while((entry = readdir(dir)) != NULL){
        if(stat(entry->d_name, &st) == -1)
            continue;

        printf("%s\t%ld bytes\t", entry->d_name, (long)st.st_size);

        if(S_ISREG(st.st_mode))
            printf("Regular File");
        else if(S_ISDIR(st.st_mode))
            printf("Directory");
        else
            printf("Other");

        printf("\n");
        count++;
    }

    printf("\nTotal entries: %d\n", count-2);
    closedir(dir);

    return 0;
}
```
