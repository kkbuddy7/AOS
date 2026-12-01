# Assignment 3: Process Environment & Process Control

## Program 1: Create N Child Processes and Display Cumulative User Time and Kernel Time

**Question:** Create `n` child processes and display their cumulative user time and kernel time.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <sys/resource.h>

int main(){
    int n, i;
    struct rusage r;

    printf("Enter number of children: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++){
        if(fork() == 0){
            for(long j = 0; j < 10000000; j++);
            exit(0);
        }
    }

    for(i = 0; i < n; i++)
        wait(NULL);

    getrusage(RUSAGE_CHILDREN, &r);

    printf("User Time   : %ld.%06ld seconds\n",
           r.ru_utime.tv_sec, r.ru_utime.tv_usec);

    printf("Kernel Time : %ld.%06ld seconds\n",
           r.ru_stime.tv_sec, r.ru_stime.tv_usec);

    return 0;
}
```

---

## Program 2: Demonstrate atexit() with Three Functions (LIFO Order)

**Question:** Demonstrate the use of `atexit()` by registering three functions and executing them in LIFO order.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>

void f1(){
    printf("Function 1 executed\n");
}

void f2(){
    printf("Function 2 executed\n");
}

void f3(){
    printf("Function 3 executed\n");
}

int main(){
    atexit(f1);
    atexit(f2);
    atexit(f3);

    printf("Main function executed\n");

    return 0;
}
```

---

## Program 3: Two-Way Communication Between Parent and Child Using Pipes

**Question:** Demonstrate two-way communication between parent and child processes using pipes.

### Source Code

```c
#include <stdio.h>
#include <unistd.h>
#include <string.h>
#include <sys/wait.h>

int main(){
    int p1[2], p2[2];
    char msg[] = "Hello Child";
    char buf[100];
    int pid;

    pipe(p1);
    pipe(p2);

    pid = fork();

    if(pid == 0){
        close(p1[1]);
        close(p2[0]);

        read(p1[0], buf, sizeof(buf));
        printf("Child received: %s\n", buf);

        strcpy(buf, "Hello Parent");
        write(p2[1], buf, strlen(buf) + 1);

        close(p1[0]);
        close(p2[1]);
    }
    else{
        close(p1[0]);
        close(p2[1]);

        write(p1[1], msg, strlen(msg) + 1);
        read(p2[0], buf, sizeof(buf));

        printf("Parent received: %s\n", buf);

        waitpid(pid, NULL, 0);

        close(p1[1]);
        close(p2[0]);
    }

    return 0;
}
```
