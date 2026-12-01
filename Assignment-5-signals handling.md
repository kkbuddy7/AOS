# Assignment 5: Signal Handling

## Program 1: Parent Sends Signals to Child (SIGHUP, SIGINT, SIGQUIT)

**Question:** Demonstrate how a parent process sends SIGHUP, SIGINT and SIGQUIT signals to a child process and how the child handles them.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <signal.h>
#include <sys/wait.h>

void handler(int sig){
    if(sig == SIGHUP)
        printf("Child received SIGHUP\n");
    else if(sig == SIGINT)
        printf("Child received SIGINT\n");
    else if(sig == SIGQUIT){
        printf("My DADDY has Killed me!!!\n");
        exit(0);
    }
}

int main(){
    int pid;

    pid = fork();

    if(pid == 0){
        signal(SIGHUP, handler);
        signal(SIGINT, handler);
        signal(SIGQUIT, handler);

        while(1)
            pause();
    }
    else if(pid > 0){
        for(int i = 0; i < 10; i++){
            sleep(3);

            if(i % 2 == 0)
                kill(pid, SIGHUP);
            else
                kill(pid, SIGINT);
        }

        kill(pid, SIGQUIT);
        wait(NULL);
    }

    return 0;
}
```

---

## Program 2: Suspending and Resuming Processes Using Signals

**Question:** Demonstrate suspending and resuming a child process using SIGSTOP and SIGCONT signals.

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

## Program 3: Handling SIGINT and SIGTERM Using Signal Handlers

**Question:** Demonstrate handling SIGINT and SIGTERM signals using signal handlers.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <signal.h>
#include <unistd.h>

void handler(int sig){
    if(sig == SIGINT)
        printf("SIGINT received - Ctrl+C pressed\n");
    else if(sig == SIGTERM){
        printf("SIGTERM received - Process terminating\n");
        exit(0);
    }
}

int main(){
    signal(SIGINT, handler);
    signal(SIGTERM, handler);

    printf("Process running. PID = %d\n", getpid());

    while(1)
        pause();

    return 0;
}
```
