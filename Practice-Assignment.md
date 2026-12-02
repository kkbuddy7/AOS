# Practice Assignment: Additional AOS Programs

## Practice Code 1: Buffer Block Allocation, Storage and Clearing

**Question:** Write a C program that demonstrates the use of buffer blocks. Use fixed-size buffers to store, display and clear the buffer block. Display the cleared buffer block.

### Source Code

```c
#include <stdio.h>
#include <string.h>
#define BLOCKS 3
#define SIZE 20

int main(){
    char buffer[BLOCKS][SIZE];
    int used[BLOCKS] = {0};
    int block = 0;

    printf("Enter string: ");
    fgets(buffer[block], SIZE, stdin);
    used[block] = 1;

    printf("\nAllocated Block: B%d\n", block + 1);
    printf("Stored String: %s", buffer[block]);

    memset(buffer[block], 0, SIZE);
    used[block] = 0;

    printf("\nCleared Block: B%d\n", block + 1);
    printf("Buffer Content: %s[EMPTY]\n", buffer[block]);

    return 0;
}
```

---

## Practice Code 2: Parent Controls Child Process Using Signals

**Question:** Write a C program where a parent process controls a child process using signals: SIGSTOP (suspend), SIGCONT (resume), and SIGTERM (terminate). The parent takes user input (`s`, `r` and `q`) to send the respective signals, handles invalid inputs, and ensures proper child termination.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <signal.h>
#include <sys/wait.h>

int main(){
    pid_t child;
    char ch;

    setbuf(stdout, NULL);
    child = fork();

    if(child == 0){
        while(1){
            printf("Child: Running...\n");
            sleep(1);
        }
    }
    else{
        while(1){
            printf("\nEnter s: Suspend, r: Resume, q: Quit: ");
            scanf(" %c", &ch);

            if(ch == 's'){
                kill(child, SIGSTOP);
                printf("Parent: Child suspended\n");
            }
            else if(ch == 'r'){
                kill(child, SIGCONT);
                printf("Parent: Child resumed\n");
            }
            else if(ch == 'q'){
                kill(child, SIGTERM);
                waitpid(child, NULL, 0);
                printf("Parent: Child terminated\n");
                break;
            }
            else{
                printf("Invalid choice\n");
            }
        }
    }

    return 0;
}
```

---

## Practice Code 3: Suspending and Resuming a Process Using SIGTSTP and SIGCONT

**Question:** Write a C program to demonstrate suspending and resuming a process using `SIGTSTP` and `SIGCONT`. Handle these signals and manage the execution state effectively.

### Source Code

```c
#include <stdio.h>
#include <unistd.h>
#include <signal.h>
#include <sys/wait.h>
#include <stdlib.h>

int main(){
    pid_t child;
    int i;

    child = fork();

    if(child == 0){
        printf("Child: Running\n");

        for(i = 1; i <= 10; i++){
            printf("Child: Working %d\n", i);
            sleep(1);
        }

        printf("Child: Finished\n");
        exit(0);
    }
    else{
        sleep(2);
        kill(child, SIGSTOP);
        printf("Parent: Child suspended\n");

        sleep(3);
        kill(child, SIGCONT);
        printf("Parent: Child resumed\n");

        wait(NULL);
    }

    return 0;
}
```

---

## Practice Code 4: Dynamic Memory Allocation Using malloc(), realloc() and free()

**Question:** Write an interactive C program demonstrating dynamic memory allocation, including allocation, reallocation and deallocation of memory. This extends the original Assignment 4 `malloc()` program.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    int *p, *temp;
    int n, newn, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    p = (int *)malloc(n * sizeof(int));

    if(p == NULL){
        printf("Memory allocation failed\n");
        return 1;
    }

    printf("Virtual Address: %p\n", (void *)p);
    printf("Enter %d numbers:\n", n);

    for(i = 0; i < n; i++)
        scanf("%d", &p[i]);

    printf("Stored values:\n");

    for(i = 0; i < n; i++)
        printf("%d ", p[i]);

    printf("\nEnter new size: ");
    scanf("%d", &newn);

    temp = (int *)realloc(p, newn * sizeof(int));

    if(temp == NULL){
        printf("Reallocation failed\n");
        return 1;
    }

    p = temp;

    if(newn > n){
        printf("Enter additional numbers:\n");

        for(i = n; i < newn; i++)
            scanf("%d", &p[i]);
    }

    printf("Values after reallocation:\n");

    for(i = 0; i < newn; i++)
        printf("%d ", p[i]);

    free(p);
    p = NULL;

    printf("\nMemory released\n");

    return 0;
}
```

---

## Practice Code 5: Directory Listing, File Creation and Reading

**Question:** Write a C program that lists all files in the current directory, allows the user to create a file with specified content, reads and displays the file's content, and ensures proper handling of file operations.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <unistd.h>
#include <dirent.h>
#include <string.h>

int main(){
    DIR *dir;
    struct dirent *entry;
    int fd;
    char filename[100], content[200], buffer[200];
    int n;

    dir = opendir(".");

    if(dir == NULL){
        printf("Unable to open directory\n");
        return 1;
    }

    printf("Files in current directory:\n");

    while((entry = readdir(dir)) != NULL)
        printf("%s\n", entry->d_name);

    closedir(dir);

    printf("\nEnter filename: ");
    scanf("%s", filename);
    getchar();

    printf("Enter file content: ");
    fgets(content, sizeof(content), stdin);

    fd = open(filename, O_CREAT | O_WRONLY | O_TRUNC, 0644);
    write(fd, content, strlen(content));
    close(fd);

    printf("\nFile created successfully\n");

    fd = open(filename, O_RDONLY);
    n = read(fd, buffer, sizeof(buffer) - 1);

    if(n >= 0){
        buffer[n] = '\0';
        printf("\nFile content:\n%s", buffer);
    }

    close(fd);

    return 0;
}
```

---

## Practice Code 6: atexit() with Memory Deallocation

**Question:** Write a C program to demonstrate the use of `atexit()` by registering three exit functions, ensuring they execute in reverse order of registration. The first exit function should free dynamically allocated memory with a NULL check condition, while the others display appropriate messages.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>

int *p;

void f1(){
    if(p != NULL){
        free(p);
        p = NULL;
        printf("Memory released\n");
    }
    else
        printf("Memory is NULL\n");
}

void f2(){
    printf("Function 2 executed\n");
}

void f3(){
    printf("Function 3 executed\n");
}

int main(){
    p = (int *)malloc(5 * sizeof(int));

    if(p == NULL){
        printf("Memory allocation failed\n");
        return 1;
    }

    atexit(f1);
    atexit(f2);
    atexit(f3);

    printf("Main function executed\n");

    return 0;
}
```

---

## Practice Code 7: Directory Listing, File Creation and Reading

**Question:** Write a C program that lists all files in the current directory, allows the user to create a file with specified content, reads and displays the file's content.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <unistd.h>
#include <dirent.h>
#include <string.h>

int main(){
    DIR *dir;
    struct dirent *entry;
    int fd, n;
    char filename[100];
    char content[200], buffer[200];

    dir = opendir(".");

    if(dir == NULL){
        printf("Directory opening failed\n");
        return 1;
    }

    printf("Files in current directory:\n");

    while((entry = readdir(dir)) != NULL)
        printf("%s\n", entry->d_name);

    closedir(dir);

    printf("\nEnter filename: ");
    scanf("%s", filename);
    getchar();

    printf("Enter content: ");
    fgets(content, sizeof(content), stdin);

    fd = open(filename, O_CREAT | O_WRONLY | O_TRUNC, 0644);
    write(fd, content, strlen(content));
    close(fd);

    printf("\nFile created successfully\n");

    fd = open(filename, O_RDONLY);
    n = read(fd, buffer, sizeof(buffer) - 1);

    if(n >= 0){
        buffer[n] = '\0';
        printf("\nFile content:\n%s", buffer);
    }

    close(fd);

    return 0;
}
```

---

## Practice Code 8: Directory Information and Sparse File Creation

**Question:** Write a C program to read the current directory and display names, size, and type of files. Display the total number of files in the current directory. Also create a file with a hole in the current directory.

### Source Code

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <dirent.h>
#include <sys/stat.h>

int main(){
    DIR *dir;
    struct dirent *entry;
    struct stat st;
    int count = 0, fd;

    dir = opendir(".");

    if(dir == NULL){
        printf("Directory opening failed\n");
        return 1;
    }

    printf("Filename\tSize\tType\n");

    while((entry = readdir(dir)) != NULL){
        if(stat(entry->d_name, &st) == -1)
            continue;

        printf("%s\t%ld bytes\t", entry->d_name, (long)st.st_size);

        if(S_ISREG(st.st_mode)){
            printf("Regular File");
            count++;
        }
        else if(S_ISDIR(st.st_mode))
            printf("Directory");
        else
            printf("Other");

        printf("\n");
    }

    printf("\nTotal files: %d\n", count);
    closedir(dir);

    fd = open("hole.txt", O_RDWR | O_CREAT | O_TRUNC, 0644);

    if(fd == -1){
        printf("File creation failed\n");
        return 1;
    }

    write(fd, "ABC", 3);
    lseek(fd, 5, SEEK_CUR);
    write(fd, "XYZ", 3);
    close(fd);

    printf("\nSparse file created successfully\n");

    return 0;
}
```

---

## Practice Code 9: File Creation, Permissions and Hard Link Renaming

**Question:** Write a C program to create a file and write data into it using `open()` and `write()`. Change its permissions using `fchmod()`, create a hard link using `link()`, and rename the hard link using `rename()`.

### Source Code

```c
#include <fcntl.h>
#include <sys/stat.h>
#include <unistd.h>
#include <stdio.h>

int main(void){
    int fd = open("demo.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);

    write(fd, "UNIX\n", 5);
    fchmod(fd, 0600);
    close(fd);

    link("demo.txt", "demo-hard");
    rename("demo-hard", "demo-copy");

    return 0;
}
```

---

## Practice Code 10: File Information, Hard Links and Current Working Directory

**Question:** Write a C program to demonstrate the use of `stat()`, `fstat()`, `link()`, `unlink()` and `getcwd()` to retrieve file information, create and remove a hard link, and display the current working directory.

### Source Code

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/stat.h>

int main(){
    int fd;
    struct stat st;
    char cwd[100];

    fd = open("demo.txt", O_RDWR | O_CREAT, 0644);
    write(fd, "UNIX\n", 5);

    stat("demo.txt", &st);
    printf("File size using stat: %ld\n", (long)st.st_size);

    fstat(fd, &st);
    printf("File size using fstat: %ld\n", (long)st.st_size);

    link("demo.txt", "demo-hard");
    printf("Hard link created\n");

    unlink("demo-hard");
    printf("Hard link removed\n");

    getcwd(cwd, sizeof(cwd));
    printf("Current working directory: %s\n", cwd);
    close(fd);
    return 0;
}
```
---

## Practice Code 11: Dynamically Create an Array in the Child and Send It to the Parent

**Question:** The child process asks the user for the array size, dynamically allocates memory, accepts array elements, and sends the array to the parent process using a pipe.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(){
    int fd[2], n, i;
    pid_t pid;

    pipe(fd);
    pid = fork();
    if(pid == 0)
    {
        close(fd[0]);
        printf("Enter array size: ");
        scanf("%d", &n);
        int *arr = malloc(n * sizeof(int));
        printf("Enter elements: ");
        for(i = 0; i < n; i++)
            scanf("%d", &arr[i]);
        write(fd[1], &n, sizeof(n));
        write(fd[1], arr, n * sizeof(int));
        free(arr);
        close(fd[1]);
        exit(0);
    }
    else
    {
        close(fd[1]);
        read(fd[0], &n, sizeof(n));
        int *arr = malloc(n * sizeof(int));
        read(fd[0], arr, n * sizeof(int));
        printf("\nParent received array:\n");
        for(i = 0; i < n; i++)
            printf("%d ", arr[i]);
        free(arr);
        close(fd[0]);
        wait(NULL);
    }
    return 0;
}
```
