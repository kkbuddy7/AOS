# Assignment 4: Memory Management

## Program 1: Shared Memory IPC Using System V Shared Memory

**Question:** Demonstrate inter-process communication using System V shared memory, where the child writes a message and the parent reads it.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>
#include <string.h>

int main(){
    int shmid;
    char *shm;

    shmid = shmget(IPC_PRIVATE, 100, IPC_CREAT | 0666);

    if(fork() == 0){
        shm = shmat(shmid, NULL, 0);
        strcpy(shm, "Hello from Child");
        printf("Child wrote message\n");
        shmdt(shm);
        exit(0);
    }
    else{
        wait(NULL);
        shm = shmat(shmid, NULL, 0);
        printf("Parent received: %s\n", shm);

        shmdt(shm);
        shmctl(shmid, IPC_RMID, NULL);
    }

    return 0;
}
```

---

## Program 2: Dynamic Memory Allocation Using malloc()

**Question:** Write a program to dynamically allocate memory for 5 integers using `malloc()`, accept values and display them.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>

int main(){
    int *p;

    p = (int *)malloc(5 * sizeof(int));

    if(p == NULL){
        printf("Memory allocation failed\n");
        return 1;
    }

    printf("Virtual Address: %p\n", (void *)p);
    printf("Enter 5 numbers:\n");

    for(int i = 0; i < 5; i++)
        scanf("%d", &p[i]);

    printf("Stored values:\n");

    for(int i = 0; i < 5; i++)
        printf("%d ", p[i]);

    //free(p);
    //p = NULL;

    return 0;
}
```
